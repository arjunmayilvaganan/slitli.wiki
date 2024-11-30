1. Install Python3 from [python.org](https://www.python.org/downloads/) or through any of your other favorite methods
2. Install PostgreSQL 16 from [postgresql.com](https://www.postgresql.org/download/)
3. Install git from [git-scm.com](https://git-scm.com/downloads)
4. Clone the repository - `git clone https://github.com/arjunmayilvaganan/slitli.git`
5. From the Project directory, install the dependencies, `pip install -r requirements.txt`
6. Set env variables
    1. `DATABASE_URL=postgres://<username>:<password>@localhost:5432/<database_name>`
    2. `FLASK_ENV=development`
7. Start the server, `python run.py`
8. The Web App will likely be running at http://127.0.0.1:3001