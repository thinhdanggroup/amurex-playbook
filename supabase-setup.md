# Supabase Database Setup for Amurex

This guide provides the complete database schema setup required for the Amurex application based on the codebase analysis.

## Required Tables

Based on the application code, the following tables are required:

### 1. users
```sql
-- Create users table (extends Supabase auth.users)
CREATE TABLE IF NOT EXISTS users (
  id UUID DEFAULT auth.uid() PRIMARY KEY,
  email TEXT UNIQUE NOT NULL,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
  
  -- Integration connections
  notion_connected BOOLEAN DEFAULT FALSE,
  notion_access_token TEXT,
  notion_workspace_id TEXT,
  notion_bot_id TEXT,
  google_docs_connected BOOLEAN DEFAULT FALSE,
  google_access_token TEXT,
  google_refresh_token TEXT,
  
  -- Feature toggles
  memory_enabled BOOLEAN DEFAULT FALSE,
  
  -- OMI integration
  omi_uid TEXT
);
```

### 2. threads (for chat/search sessions)
```sql
CREATE TABLE IF NOT EXISTS threads (
  id SERIAL PRIMARY KEY,
  user_id UUID REFERENCES auth.users(id) ON DELETE CASCADE,
  title TEXT,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);
```

### 3. messages (for chat history within threads)
```sql
CREATE TABLE IF NOT EXISTS messages (
  id SERIAL PRIMARY KEY,
  thread_id INTEGER REFERENCES threads(id) ON DELETE CASCADE,
  user_id UUID REFERENCES auth.users(id) ON DELETE CASCADE,
  query TEXT NOT NULL,
  reply TEXT,
  sources JSONB DEFAULT '[]'::jsonb,
  completion_time REAL,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);
```

### 4. documents (for stored documents/files)
```sql
CREATE TABLE IF NOT EXISTS documents (
  id SERIAL PRIMARY KEY,
  user_id UUID REFERENCES auth.users(id) ON DELETE CASCADE,
  title TEXT NOT NULL,
  text TEXT,
  url TEXT,
  tags TEXT[],
  checksum TEXT UNIQUE,
  type TEXT, -- 'manual', 'notion', 'google_docs', 'obsidian', etc.
  meta JSONB DEFAULT '{}'::jsonb,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);
```

### 5. page_sections (for document embeddings/search)
```sql
-- Enable the vector extension
CREATE EXTENSION IF NOT EXISTS vector;

CREATE TABLE IF NOT EXISTS page_sections (
  id SERIAL PRIMARY KEY,
  document_id INTEGER REFERENCES documents(id) ON DELETE CASCADE,
  context TEXT NOT NULL,
  embedding vector(1536), -- OpenAI embedding dimensions
  created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);

-- Create index for vector similarity search
CREATE INDEX ON page_sections USING ivfflat (embedding vector_cosine_ops);
```

### 6. late_meeting (for meeting transcripts and data)
```sql
CREATE TABLE IF NOT EXISTS late_meeting (
  id SERIAL PRIMARY KEY,
  meeting_id TEXT UNIQUE NOT NULL,
  user_ids UUID[] DEFAULT '{}', -- Array of user IDs who participated
  meeting_title TEXT,
  transcript TEXT, -- Can be URL or actual transcript text
  summary TEXT,
  action_items TEXT,
  meeting_start_time TIMESTAMP WITH TIME ZONE,
  shared_with TEXT[] DEFAULT '{}', -- Array of email addresses
  created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);
```

### 7. emails (for Gmail integration)
```sql
CREATE TABLE IF NOT EXISTS emails (
  id SERIAL PRIMARY KEY,
  user_id UUID REFERENCES auth.users(id) ON DELETE CASCADE,
  message_id TEXT UNIQUE NOT NULL,
  thread_id TEXT,
  sender TEXT,
  subject TEXT,
  content TEXT,
  snippet TEXT,
  received_at TIMESTAMP WITH TIME ZONE,
  is_read BOOLEAN DEFAULT FALSE,
  category TEXT,
  is_categorized BOOLEAN DEFAULT FALSE,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);
```

### 8. user_gmails (for Gmail connection tracking)
```sql
CREATE TABLE IF NOT EXISTS user_gmails (
  id SERIAL PRIMARY KEY,
  user_id UUID REFERENCES auth.users(id) ON DELETE CASCADE,
  gmail_address TEXT,
  access_token TEXT,
  refresh_token TEXT,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);
```

### 9. sessions (for memory/conversation history)
```sql
CREATE TABLE IF NOT EXISTS sessions (
  id SERIAL PRIMARY KEY,
  user_id UUID REFERENCES auth.users(id) ON DELETE CASCADE,
  query TEXT NOT NULL,
  response TEXT,
  sources JSONB DEFAULT '[]'::jsonb,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);
```

### 10. message_history (for real-time message sync)
```sql
CREATE TABLE IF NOT EXISTS message_history (
  id SERIAL PRIMARY KEY,
  user_id UUID REFERENCES auth.users(id) ON DELETE CASCADE,
  content TEXT,
  type TEXT, -- 'user' or 'assistant'
  created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);
```

### 11. analytics (for user tracking)
```sql
CREATE TABLE IF NOT EXISTS analytics (
  id SERIAL PRIMARY KEY,
  user_id UUID REFERENCES auth.users(id) ON DELETE CASCADE,
  event_type TEXT NOT NULL,
  meeting_id TEXT,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);
```

### 12. memories (for AI memory/context)
```sql
CREATE TABLE IF NOT EXISTS memories (
  id SERIAL PRIMARY KEY,
  user_id UUID REFERENCES auth.users(id) ON DELETE CASCADE,
  content TEXT NOT NULL,
  context JSONB DEFAULT '{}'::jsonb,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);
```

### 13. Team-related tables
```sql
-- Teams table
CREATE TABLE IF NOT EXISTS teams (
  id SERIAL PRIMARY KEY,
  team_name TEXT NOT NULL,
  location TEXT,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);

-- Team members junction table
CREATE TABLE IF NOT EXISTS team_members (
  id SERIAL PRIMARY KEY,
  team_id INTEGER REFERENCES teams(id) ON DELETE CASCADE,
  user_id UUID REFERENCES auth.users(id) ON DELETE CASCADE,
  role TEXT DEFAULT 'member', -- 'admin', 'member', etc.
  created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
  UNIQUE(team_id, user_id)
);

-- Meetings-teams junction table
CREATE TABLE IF NOT EXISTS meetings_teams (
  id SERIAL PRIMARY KEY,
  meeting_id INTEGER REFERENCES late_meeting(id) ON DELETE CASCADE,
  team_id INTEGER REFERENCES teams(id) ON DELETE CASCADE,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);
```

## Database Functions

### Vector Similarity Search Function
```sql
CREATE OR REPLACE FUNCTION match_page_sections(
  query_embedding vector(1536),
  similarity_threshold float,
  match_count int,
  user_id uuid
)
RETURNS TABLE (
  document_id integer,
  context text,
  similarity float
)
LANGUAGE plpgsql
AS $$
BEGIN
  RETURN QUERY
  SELECT
    ps.document_id,
    ps.context,
    (ps.embedding <#> query_embedding) * -1 as similarity
  FROM
    page_sections ps
    INNER JOIN documents d ON ps.document_id = d.id
  WHERE
    d.user_id = match_page_sections.user_id
    AND (ps.embedding <#> query_embedding) * -1 > similarity_threshold
  ORDER BY
    similarity DESC
  LIMIT match_count;
END;
$$;
```

### Auto-update timestamps trigger
```sql
CREATE OR REPLACE FUNCTION update_updated_at_column()
RETURNS TRIGGER AS $$
BEGIN
    NEW.updated_at = NOW();
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER update_users_updated_at
BEFORE UPDATE ON users
FOR EACH ROW
EXECUTE FUNCTION update_updated_at_column();
```

### Auto-create user profile trigger
```sql
CREATE OR REPLACE FUNCTION public.handle_new_user() 
RETURNS TRIGGER AS $$
BEGIN
  INSERT INTO public.users (id, email)
  VALUES (NEW.id, NEW.email);
  RETURN NEW;
END;
$$ LANGUAGE plpgsql SECURITY DEFINER;

CREATE TRIGGER on_auth_user_created
  AFTER INSERT ON auth.users
  FOR EACH ROW EXECUTE PROCEDURE public.handle_new_user();
```

## Storage Buckets

Create the following storage buckets in Supabase Storage:

### 1. meeting_context_files
```sql
-- For meeting-related files and attachments
INSERT INTO storage.buckets (id, name, public) 
VALUES ('meeting_context_files', 'meeting_context_files', false);
```

### 2. transcripts
```sql
-- For meeting transcript files
INSERT INTO storage.buckets (id, name, public) 
VALUES ('transcripts', 'transcripts', false);
```

## Row Level Security (RLS) Policies

Enable RLS and create policies for data security:

```sql
-- Enable RLS on all user tables
ALTER TABLE users ENABLE ROW LEVEL SECURITY;
ALTER TABLE threads ENABLE ROW LEVEL SECURITY;
ALTER TABLE messages ENABLE ROW LEVEL SECURITY;
ALTER TABLE documents ENABLE ROW LEVEL SECURITY;
ALTER TABLE page_sections ENABLE ROW LEVEL SECURITY;
ALTER TABLE late_meeting ENABLE ROW LEVEL SECURITY;
ALTER TABLE emails ENABLE ROW LEVEL SECURITY;
ALTER TABLE sessions ENABLE ROW LEVEL SECURITY;
ALTER TABLE analytics ENABLE ROW LEVEL SECURITY;
ALTER TABLE memories ENABLE ROW LEVEL SECURITY;

-- Example policies (users can only access their own data)
CREATE POLICY "Users can view own profile" ON users FOR SELECT USING (auth.uid() = id);
CREATE POLICY "Users can update own profile" ON users FOR UPDATE USING (auth.uid() = id);

CREATE POLICY "Users can view own threads" ON threads FOR SELECT USING (auth.uid() = user_id);
CREATE POLICY "Users can insert own threads" ON threads FOR INSERT WITH CHECK (auth.uid() = user_id);
CREATE POLICY "Users can update own threads" ON threads FOR UPDATE USING (auth.uid() = user_id);
CREATE POLICY "Users can delete own threads" ON threads FOR DELETE USING (auth.uid() = user_id);

-- Similar policies for other tables...
```

## Required Environment Variables

Ensure these environment variables are set in your Supabase project:

- `NEXT_PUBLIC_SUPABASE_URL`: Your Supabase project URL
- `NEXT_PUBLIC_SUPABASE_ANON_KEY`: Your Supabase anon/public key  
- `SUPABASE_SERVICE_ROLE_KEY`: Your Supabase service role key (for server operations)

## Setup Instructions

1. **Create a new Supabase project** at https://supabase.com

2. **Enable required extensions** in SQL Editor:
   ```sql
   CREATE EXTENSION IF NOT EXISTS vector;
   ```

3. **Run the table creation scripts** in the SQL Editor in this order:
   - users table
   - teams and team_members tables
   - threads and messages tables
   - documents and page_sections tables
   - late_meeting table
   - emails and user_gmails tables
   - sessions, analytics, memories tables

4. **Create the database functions** (match_page_sections, triggers)

5. **Create storage buckets** for file storage

6. **Set up RLS policies** for data security

7. **Configure environment variables** in your application

8. **Test the connection** by starting your Docker containers

The database schema error should be resolved once all these tables are created in your Supabase project.