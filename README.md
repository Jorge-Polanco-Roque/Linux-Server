README.md

* Ejecutar el playbook:
ansible-playbook -i inventory.ini playbook.yml -K
ansible-playbook -i inventory.ini playbook.yml -K --user=myappuser

* Preparar la base de datos PostgreSQL:
sudo -u postgres psql myappdb -c "CREATE TABLE IF NOT EXISTS \"user\" (id SERIAL PRIMARY KEY, name VARCHAR(50) NOT NULL);"
sudo -u postgres psql myappdb -c "INSERT INTO \"user\" (name) VALUES ('Alice'), ('Bob'), ('Charlie');"

* Verificar que el servicio estè activo:
sudo systemctl status backend
curl http://localhost:8000

* Entrar a postgres:
sudo -u postgres psql

---

* Ansible - Inicar:
ansible backend -i inventory.ini -m systemd -a "name=backend.service state=started" -b

* Ansible - Detener:
ansible backend -i inventory.ini -m systemd -a "name=backend.service state=stopped" -b

* Ansible - Reiniciar:
ansible backend -i inventory.ini -m systemd -a "name=backend.service state=restarted" -b

* Ansible - Estado:
ansible backend -i inventory.ini -m shell -a "systemctl status backend.service" -b -K

---
