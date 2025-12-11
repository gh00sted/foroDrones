# 🚁 ForoDrones

> Una plataforma comunitaria moderna para entusiastas de drones. Comparte experiencias, publica posts, comenta y conecta con otros pilotos y amantes de la tecnología de drones.

<p align="center">
  <img src="https://img.shields.io/badge/Laravel-11-FF2D20?style=flat-square&logo=laravel" alt="Laravel">
  <img src="https://img.shields.io/badge/PHP-8.2-777BB4?style=flat-square&logo=php" alt="PHP">
  <img src="https://img.shields.io/badge/Vue.js-3-4FC08D?style=flat-square&logo=vue.js" alt="Vue.js">
  <img src="https://img.shields.io/badge/MySQL-8-00758F?style=flat-square&logo=mysql" alt="MySQL">
  <img src="https://img.shields.io/badge/License-MIT-green?style=flat-square" alt="License">
</p>

---

## 📋 Descripción

**ForoDrones** es una aplicación web interactiva diseñada para crear una comunidad activa de entusiastas de drones. Permite a los usuarios publicar contenido, comentar en posts de otros, participar en discusiones y compartir experiencias sobre tecnología de drones.

### Características principales

✨ **Autenticación segura** - Registro e inicio de sesión con Laravel Sanctum  
📝 **Sistema de posts** - Publica y gestiona tus contenidos  
💬 **Comentarios en tiempo real** - Comenta en posts de la comunidad  
👤 **Perfiles de usuario** - Personaliza tu perfil y sigue a otros usuarios  
🎨 **Interfaz moderna** - Frontend responsivo con Vue.js y Vite  
🔐 **Gestión de permisos** - Control de acceso granular con Laravel Policies  
📱 **Diseño responsive** - Compatible con dispositivos móviles y escritorio  

---

## 🛠️ Stack Tecnológico

### Backend
- **[Laravel 11](https://laravel.com/)** - Framework PHP moderno y elegante
- **[Laravel Sanctum](https://laravel.com/docs/sanctum)** - Autenticación API basada en tokens
- **[Eloquent ORM](https://laravel.com/docs/eloquent)** - Mapeo objeto-relacional
- **[Migrations](https://laravel.com/docs/migrations)** - Control de versiones de base de datos

### Frontend
- **[Vue.js 3](https://vuejs.org/)** - Framework JavaScript progresivo
- **[Vite](https://vitejs.dev/)** - Empaquetador de módulos rápido
- **[SASS/SCSS](https://sass-lang.com/)** - Preprocesador CSS avanzado
- **[Bootstrap](https://getbootstrap.com/)** - Framework CSS responsivo

### Base de Datos
- **[MySQL 8](https://www.mysql.com/)** - Sistema de gestión de base de datos relacional

### Herramientas de Desarrollo
- **[Composer](https://getcomposer.org/)** - Gestor de dependencias PHP
- **[NPM](https://www.npmjs.com/)** - Gestor de paquetes JavaScript
- **[PHPUnit](https://phpunit.de/)** - Framework de testing para PHP

---

## 📦 Requisitos Previos

- PHP 8.2 o superior
- Composer
- Node.js 16+ y NPM
- MySQL 8 o superior
- Git

---

## 🚀 Instalación

### 1. Clonar el repositorio

```bash
git clone https://github.com/gh00sted/foroDrones.git
cd foroDrones
```

### 2. Instalar dependencias PHP

```bash
composer install
```

### 3. Instalar dependencias Node.js

```bash
npm install
```

### 4. Configurar archivo .env

```bash
cp .env.example .env
php artisan key:generate
```

Edita el archivo `.env` y configura:
- `DB_DATABASE` - Nombre de tu base de datos
- `DB_USERNAME` - Usuario de MySQL
- `DB_PASSWORD` - Contraseña de MySQL

### 5. Ejecutar migraciones

```bash
php artisan migrate
```

### 6. Compilar assets

```bash
npm run build
```

O para desarrollo con hot reload:
```bash
npm run dev
```

### 7. Iniciar el servidor

```bash
php artisan serve
```

La aplicación estará disponible en `http://localhost:8000`

---

## 📂 Estructura del Proyecto

```
foroDrones/
├── app/
│   ├── Http/
│   │   └── Controllers/          # Controladores de la aplicación
│   ├── Models/                   # Modelos Eloquent
│   └── Providers/                # Service providers
├── database/
│   ├── migrations/               # Migraciones de base de datos
│   ├── seeders/                  # Seeders para datos iniciales
│   └── factories/                # Factories para testing
├── resources/
│   ├── js/                       # Componentes Vue.js
│   ├── css/                      # Estilos SCSS
│   └── views/                    # Vistas Blade
├── routes/
│   ├── api.php                   # Rutas API
│   └── web.php                   # Rutas web
├── storage/                      # Almacenamiento de archivos
├── tests/                        # Tests automatizados
└── public/                       # Archivos públicos
```

---

## 🔄 Flujo de Trabajo

### Crear un post
1. Inicia sesión en tu cuenta
2. Navega a "Nuevo Post"
3. Escribe tu contenido
4. Publica el post

### Comentar en posts
1. Visualiza un post
2. Desplázate al final de la página
3. Escribe tu comentario
4. Envía el comentario

### Gestionar tu perfil
1. Accede a tu página de perfil
2. Edita tu información personal
3. Guarda los cambios

---

## 🧪 Testing

Ejecuta los tests con:

```bash
php artisan test
```

---

## 📝 Licencia

Este proyecto está bajo la licencia MIT. Consulta el archivo [LICENSE](LICENSE) para más detalles.

---

## 🤝 Contribuir

Las contribuciones son bienvenidas. Para contribuir:

1. Fork el repositorio
2. Crea una rama para tu feature (`git checkout -b feature/AmazingFeature`)
3. Commit tus cambios (`git commit -m 'Add some AmazingFeature'`)
4. Push a la rama (`git push origin feature/AmazingFeature`)
5. Abre un Pull Request

---

## 📞 Contacto

Para reportar bugs o sugerencias, abre un [issue](https://github.com/gh00sted/foroDrones/issues).

---

<p align="center">
  Hecho con ❤️ para la comunidad de drones
</p>

## Contributing

Thank you for considering contributing to the Laravel framework! The contribution guide can be found in the [Laravel documentation](https://laravel.com/docs/contributions).

## Code of Conduct

In order to ensure that the Laravel community is welcoming to all, please review and abide by the [Code of Conduct](https://laravel.com/docs/contributions#code-of-conduct).

## Security Vulnerabilities

If you discover a security vulnerability within Laravel, please send an e-mail to Taylor Otwell via [taylor@laravel.com](mailto:taylor@laravel.com). All security vulnerabilities will be promptly addressed.

## License

The Laravel framework is open-sourced software licensed under the [MIT license](https://opensource.org/licenses/MIT).
