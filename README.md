# Airflow setup
Docs: https://airflow.apache.org/docs/apache-airflow/stable/howto/docker-compose/index.html

Important notes:
- To stop and delete containers, delete volumes with database data and download images, run: `docker compose down --volumes --rmi all`