# Hosted classroom demo
Render uses a generated ADMIN_PASSWORD (username admin). View the value privately in Render Dashboard → service → Environment. Do not share or commit it.
Public visitors can browse and submit demo recipes. Admin page, submitted email addresses, creation and deletion endpoints require authentication. Only use fictional submission data.
Startup initializes the database in a transaction and seeds only when the recipes table did not exist. Existing records are never reset on startup.
The free Render web service and free PostgreSQL instance are declared in render.yaml. The original local project and main branch remain unchanged.
