# Supabase

Estrutura de banco de dados versionada do Anibox.

As migrations SQL ficam em `supabase/migrations/` e devem ser aplicadas ao banco de produção a partir da branch `main` pela integração GitHub do Supabase.

## Migration inicial

A migration `20260903195000_initial_schema.sql` é a migration canônica de criação do schema inicial e deve ser mantida sincronizada com `backend/prisma/schema.prisma`.

A migration `20260905123000_init.sql` foi mantida no histórico, mas agora é intencionalmente vazia: sua versão anterior repetia a criação dos mesmos tipos, tabelas, índices e constraints da migration inicial. Não remova nem renomeie essa migration, pois ambientes que já registraram sua versão precisam preservar o histórico.

Antes de aplicar migrations em um projeto Supabase existente, confira o histórico em `supabase_migrations.schema_migrations` e faça backup. Não execute manualmente o SQL inicial sobre um banco que já contenha essas tabelas.

O schema de dados atual do backend está definido em `backend/prisma/schema.prisma`. Novas alterações devem ser adicionadas como migrations incrementais, sem reescrever migrations já aplicadas.
