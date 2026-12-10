# 1. Arreglar permisos de tu carpeta y la de Ansible
sudo chown -R isaac:isaac /home/isaac
mkdir -p /home/isaac/.ansible/tmp

# 2. Instalar Ansible y pip (omite el registro si ya lo hiciste)
sudo dnf install ansible-core python3-pip -y

# 3. Instalar pywinrm sin entorno virtual
pip install --user pywinrm || pip install --user --break-system-packages pywinrm

# 4. Colecciones
ansible-galaxy collection install ansible.windows chocolatey.chocolatey

# 5. Carpeta, inventario y playbook
mkdir -p ~/practica-ansible && cd ~/practica-ansible

cat > inventario.ini << 'EOF'
[windows]
10.0.2.2

[windows:vars]
ansible_user=TuUsuarioWindows
ansible_password=TuContraseña
ansible_connection=winrm
ansible_winrm_transport=basic
ansible_port=5985
ansible_winrm_server_cert_validation=ignore
EOF

cat > notepadpp.yml << 'EOF'
---
- name: Instalar Notepad++ en Windows
  hosts: windows
  tasks:
    - name: Instalar Notepad++ con Chocolatey
      chocolatey.chocolatey.win_chocolatey:
        name: notepadplusplus
        state: present
EOF

# 6. Editar usuario y contraseña de Windows
nano inventario.ini

# 7. Probar y ejecutar (después de hacer la Parte de Windows)
ansible windows -i inventario.ini -m ansible.windows.win_ping
ansible-playbook -i inventario.ini notepadpp.yml# Practica
