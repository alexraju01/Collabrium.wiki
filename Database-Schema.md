This is where the schema of the model go

## Tables

### Users
| Column | Type | Constraints | Description | 
|--------|------|-------------|-------------|
| ID | INT | PRIMARY KEY | Unique user identifier |
| user_name | VARCHAR | NOT NULL | User's first name |
| email | VARCHAR | UNIQUE, NOT NULL | User's email address |
| role | VARCHAR | NOT NULL | User's role in the system |

### Projects/Workspaces
| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| ID | INT | PRIMARY KEY | Unique project identifier |
| project_name | VARCHAR | NOT NULL | Name of the project |
| project_manager | INT | FOREIGN KEY (Users.ID) | User managing the project |
| project_description | TEXT | | Project description |
| created_date | DATE | | Project creation date |
| start_date | DATE | | Project start date |
| planned_end_date | DATE | | Project planned end date |
| actual_end_date | DATE | | Project actual end date |
| project_status | VARCHAR | | Current project status |
| protected_project | BOOLEAN | | Whether project is protected |

### WorkPackages
| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| ID | INT | PRIMARY KEY | Unique work package identifier |
| wp_name | VARCHAR | NOT NULL | Work package name |
| wp_description | TEXT | | Work package description |
| created_by | INT | FOREIGN KEY (Users.ID) | User who created the work package |
| created_date | DATE | | Creation date |
| start_date | DATE | | Work package start date |
| wp_status | VARCHAR | | Work package status |
| completion_percentage | DECIMAL(5,2) | | Progress percentage (0-100) |
| associated_project | INT | FOREIGN KEY (Projects.ID) | Parent project |

### Tasks
| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| ID | INT | PRIMARY KEY | Unique task identifier |
| task_name | VARCHAR | NOT NULL | Task name |
| task_description | TEXT | | Task description |
| created_by | INT | FOREIGN KEY (Users.ID) | User who created the task |
| created_date | DATE | | Creation date |
| assigned_to | INT | FOREIGN KEY (Users.ID) | User assigned to the task |
| status | VARCHAR | | Task status |
| due_date | DATE | | Task due date |
| priority | VARCHAR | | Task priority level |
| associated_wp | INT | FOREIGN KEY (WorkPackages.ID) | Parent work package |

### TimeLogs
| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| ID | INT | PRIMARY KEY | Unique timelog identifier |
| created_by | INT | FOREIGN KEY (Users.ID) | User who created the log |
| last_updated | TIMESTAMP | | Last update timestamp |
| date | DATE | NOT NULL | Log date |
| duration | DECIMAL(8,2) | NOT NULL | Time spent in hours |
| associated_task | INT | FOREIGN KEY (Tasks.ID) | Associated task |
| associated_wp | INT | FOREIGN KEY (WorkPackages.ID) | Associated work package |
| associated_project | INT | FOREIGN KEY (Projects.ID) | Associated project |

### Comments
| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| ID | INT | PRIMARY KEY | Unique comment identifier |
| created_by | INT | FOREIGN KEY (Users.ID) | User who created the comment |
| last_updated | TIMESTAMP | | Last update timestamp |
| content | TEXT | NOT NULL | Comment content |
| associated_task | INT | FOREIGN KEY (Tasks.ID) | Associated task |
| associated_wp | INT | FOREIGN KEY (WorkPackages.ID) | Associated work package |
| associated_project | INT | FOREIGN KEY (Projects.ID) | Associated project |
