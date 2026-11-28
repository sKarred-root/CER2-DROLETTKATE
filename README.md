# CERTAMEN 2 EIN082B

### Requisitos previos:
- Python instalado. Verificar:
```bash 
python --version
```
### Instalación y Configuración:
- Descargar o clonar proyecto

- Instalar Dependencias
```bash
pip install -r requirements.txt
```
- Configurar Base de Datos
```bash
python manage.py migrate
```
- Ejecutar Aplicación
```bash
python manage.py runserver
```
### Creación de Usuario Administrador (Para pruebas de gestión y permisos):
```bash
python manage.py createsuperuser
```
