# Ejercicio 2B. Blog Lagrange con AWS Amplify y GitHub (CI/CD)
## Nerea Jiménez Grueira
### Este ejercicio se desplegó en un Bucket S3 de AWS, pero están documentados los pasos para desplegarlo en Amplify.

En este ejercicio se va a realizar el despliegue del Ejercicio2A de la Actividad2.1 en AWS Amplify.

| Ejercicio | Plataforma | Quién compila | Salida | URL |
|---|---|---|---|---|
| 2A | GitHub Pages (`main` + `/docs`) | Yo, en local | `docs/` | `https://nereajimenezgrueira.github.io/actividad21-2A/` |
| 2B | AWS Amplify Hosting (CI/CD desde `main`) | Amplify | `_site/` | `https://main.XXXX.amplifyapp.com` |

## Compilar en local
El primer paso consistirá en compilar el sitio en local para que genere la salida en sus respectivas carpetas y así poder desplegarlas tanto en GitHub Pages, como en AWS Amplify. Primero, lo compilo de forma que la salida sea en una carpeta **docs/**, que es la que se va a desplegar desde la rama **main** en GitHub Pages.  
Para desplegarlo en Amplify, hago una copia del fichero _config.yml que se llame _config-aws.yml.


```bash
# 2A · GitHub Pages (salida en docs/)
bundle exec jekyll build -d docs --config _config.yml

# 2B · Amplify (salida en _site/)
JEKYLL_ENV=production bundle exec jekyll build --config _config-aws.yml
```

 **Regla: docs/ se compila siempre con _config.yml; _site/ solo con`_config-aws.yml.**

## Pasos del ejercicio 2B

### 1. Plantillas válidas para ambas plataformas

El tema usaba `{{ site.github.url }}`, que solo existe al compilar en GitHub Pages y daba enlaces sin prefijo y daba un error 404 al acceder al About, Contact, Writing y a los posts.. Lo sustituí por `{{ site.baseurl }}` para solucionarlo:

```bash
grep -rl "site.github.url" _includes _layouts | xargs sed -i 's/{{ *site\.github\.url *}}/{{ site.baseurl }}/g'
```

### 2. Preparar el repositorio

1. Crear `_config-aws.yml` como copia completa de `_config.yml` cambiando:
   ```yaml
   baseurl: ""
   url: ""                  
   destination: _site
   exclude:
     - docs
     - vendor
     - README.md
     - LICENSE.md
     - amplify.yml
   ```
2. Crear `amplify.yml` en la raíz:
   ```yaml
   version: 1
   frontend:
     phases:
       preBuild:
         commands:
           - ruby -v
           - gem install bundler
           - bundle config set path 'vendor/bundle'
           - bundle install
       build:
         commands:
           - JEKYLL_ENV=production bundle exec jekyll build --config _config-aws.yml
     artifacts:
       baseDirectory: _site
       files:
         - '**/*'
     cache:
       paths:
         - 'vendor/**/*'
   ```
3. Probar en local y subir:
   ```bash
   JEKYLL_ENV=production bundle exec jekyll build --config _config-aws.yml
   ls _site/index.html _site/404.html
   git add _config-aws.yml amplify.yml .gitignore Gemfile Gemfile.lock
   git commit -m "Ejercicio 2B: configuración para Amplify"
   git push origin main
   ```

### 3. Crear la app en Amplify

1. **Amplify → Crear aplicación → GitHub**, autorizar y elegir el repositorio `actividad21-2A` y la rama `main`.
2. Comprobar que Amplify lee `amplify.yml` y que el directorio de salida es `_site`.
3. **Guardar e implementar** y seguir las fases **Provision → Build → Deploy** en el log.
4. Abrir `https://main.XXXX.amplifyapp.com`, escribir esa URL en `url:` de `_config-aws.yml`, hacer `git push` y comprobar que Amplify vuelve a desplegar solo.