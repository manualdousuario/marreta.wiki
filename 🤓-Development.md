1. First, clone the project:
```bash 
git clone https://github.com/manualdousuario/marreta/
cd marreta/app
```

2. Install the project dependencies:
```bash
composer install
npm install
```

3. Create the configuration file: 
```bash
cp .env.sample .env
```

4. Configure the environment variables in `.env`

5. Use the `default.conf` as a base for NGINX or point your webservice to `app/`

Gulp is used to compile Sass to CSS, minify JavaScript, use: `gulp`