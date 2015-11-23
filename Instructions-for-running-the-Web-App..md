1. Install Python 2.7.x from [python.org](https://www.python.org/downloads).
2. Install PostgreSQL 9.x from [postgresql.com](https://www.python.org/downloads).
3. Install git from [git-scm.com](https://git-scm.com/downloads).
4. Clone the repository - `git clone https://github.com/arjunmayilvaganan/Slitli.git`.
5. From the Project directory, install the dependencies, `pip install -r requirements.txt`.
6. The required Table structure - (id (SERIAL) PRIMARY KEY, longurl (TEXT), alias (TEXT), clicks (INT)).
7. Create the necessary DB, Table and change the configuration accordingly inside run.py.
8. Start the server, `python run.py`.
9. The Web App must be running at http://localhost:5000