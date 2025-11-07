# ⚙️ Guía de Instalación Local (Frontend)

Esta guía te permite configurar y ejecutar el Front-end en tu máquina de desarrollo.

### 1. Requisitos Previos

* **Node.js:** Versión 20.x o superior.
* **Backend en ejecución:** Asegúrate de que el **[Backend](#wiki-para-el-repositorio-backend-express-postgresql)** esté iniciado para que la aplicación cargue datos.

### 2. Puesta en Marcha

1.  Clona el repositorio e ingresa al directorio:
    ```bash
    git clone https://github.com/PowerSystem2024/Genezis-Repo-Frontend-Ecommerce
    cd Genezis-Repo-Frontend-Ecommerce
    ```
2.  Instala todas las dependencias:
    ```bash
    npm install
    # o si usas yarn: yarn install
    ```

### 3. Configuración de Entorno (`.env`)

Crea un archivo llamado **`.env`** en la raíz del proyecto para definir la conexión a la API.

**Contenido del archivo `.env`:**
```env
# URL base de la API del Backend.
# USA TU URL LOCAL si el backend está en desarrollo (ej: http://localhost:3000/api)
VITE_API_BASE_URL=[https://genezis-repo-backend-ecommerce-production.up.railway.app/api](https://genezis-repo-backend-ecommerce-production.up.railway.app/api)
```
### 4. Ejecutar el Proyecto:

Inicia el servidor de desarrollo con Vite:
```bash
npm run dev
```

La aplicación estará disponible en la URL que indique Vite (típicamente http://localhost:5173/).
