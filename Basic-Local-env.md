This GitHub repository is our project's central hub, alongside our main database running in an AWS EC2 instance. To facilitate collaboration, it's recommended that each team member set up a local environment for controlled development, testing, and experimentation.

Each local environment will consist of two components:

- A clone of the Sondondo repository
- A remote connection to the central database

## Repository clone

### Prerequisites

Before cloning the repository, make sure you have:

- A [Github](https://github.com/) account
- Git installed on your local machine ([Download](https://git-scm.com/downloads))
- An [SSH key](https://github.com/settings/keys) or a [Personal access token](https://github.com/settings/tokens) connected to your GitHub account

> 💡 Use SSH if you’re familiar with public/private key authentication. PATs are easier for beginners but may require re-authentication over time.

### Clone the Repo

If using a Personal Access Token (HTTPS method):

```
git clone https://github.com/UCSB-AMPLab/sondondo.git
```

If using an SSH key:

```
git clone git@github.com:UCSB-AMPLab/sondondo.git
```

Then, navigate into the project folder:

```
cd sondondo
```

## Connect to the Remote Database

Use [DBeaver](https://dbeaver.io/download/) (or your preferred database client) to browse and query the central PostgreSQL database.

### Set Up the Connection

- Host: `18.133.242.232`
- Port: `5432`
- Database: `sondondo`
- Username/Password: (credentials given to you)
