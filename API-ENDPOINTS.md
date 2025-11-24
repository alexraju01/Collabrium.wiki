# Authentication:
POST   /api/auth/register
POST   /api/auth/login
POST   /api/auth/logout
GET    /api/auth/me

# Workspaces:
GET    /api/workspaces              (my workspaces)
POST   /api/workspaces              (create)
GET    /api/workspaces/:id          (get one)
PUT    /api/workspaces/:id          (update)
DELETE /api/workspaces/:id          (delete)

# Workspace members:
GET    /api/workspaces/:id/members
POST   /api/workspaces/:id/members  (add member)
DELETE /api/workspaces/:id/members/:userId
PUT    /api/workspaces/:id/members/:userId/role

# Lists:
GET    /api/workspaces/:id/lists
POST   /api/workspaces/:id/lists
PUT    /api/lists/:id
DELETE /api/lists/:id

# Tasks:
GET    /api/lists/:id/tasks
POST   /api/lists/:id/tasks
GET    /api/tasks/:id
PUT    /api/tasks/:id
DELETE /api/tasks/:id
PATCH  /api/tasks/:id/assign        (assign user)
PATCH  /api/tasks/:id/complete      (toggle complete)

# Dashboards(phase 1):
GET    /api/dashboard/personal      (my tasks)
GET    /api/dashboard/workspace/:id (workspace overview)


