sid-lppm-sttnfThis is the project scaffold for SID LPPM STT-NF, built with Laravel 10, Filament 3, and Docker.Running the ProjectCreate Project Files:Ensure you have all the files (docker-compose.yml, composer.json, .env.example, README.md, and the docker/ directory).Create empty directories that Laravel needs: app, database/seeders, database/factories, tests.Build and Start Containers:docker-compose up -d --build
Install Dependencies:This will install all packages from composer.json.docker-compose exec app composer install
Set Up Environment:Copy the example environment file. (The post-root-package-install script might do this, but manually is safer at first).docker-compose exec app cp .env.example .env
Generate the application key.docker-compose exec app php artisan key:generate
Run Migrations & Seeders:docker-compose exec app php artisan migrate --seed
Link Storage:docker-compose exec app php artisan storage:link
Access the Application:You can now run the development server:docker-compose exec app php artisan serve --host=0.0.0.0
The application will be available at http://localhost:8000.