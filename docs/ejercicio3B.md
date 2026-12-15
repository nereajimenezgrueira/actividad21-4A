# Ejercicio 3B: despliegue manual en AWS Amplify (sin Git)
## Nerea Jiménez Grueira

## 1. Preparar el sitio y crear el ZIP
Modifico el _config.yml para que el sitio se vea desde la raíz.

```yaml
baseurl: ""
```

Después, compilo y comprimo el **contenido de _site** para que index.html quede en la raíz del .zip:

```bash
bundle exec jekyll build --config _config-aws.yml   # sin ese archivo: bundle exec jekyll build
rm -f ~/sitio.zip
cd _site && zip -r ~/sitio.zip . && cd ..
```

## 2. Crear la aplicación en Amplify

1. Voy a **Amplify → Crear aplicación → Implementar sin Git**.
2. Indico el nombre de la aplicación y, como nombre de rama, `staging`.

## 3. Desplegar

1. Arrastro `sitio.zip`.
2. Pulso **Guardar e implementar**.
3. Abro `https://staging.XXXX.amplifyapp.com`.

## 4. Actualizar el sitio

1. Hago un cambio en el sitio.
2. Repito el paso 1 para regenerar el ZIP.
3. En la rama `staging`, pulso **Implementar actualizaciones** y subir el nuevo ZIP.

## 5. Segunda rama: producción (opcional)

Creo la rama `main` en la misma aplicación.

```bash
aws amplify create-branch --app-id APP_ID --branch-name main
```

Despliego la versión definitiva desde la consola: elegir la rama `main` y subir el ZIP. También se puede hacer con la CLI:

```bash
aws amplify create-deployment --app-id APP_ID --branch-name main

curl -T ~/sitio.zip "ZIP_UPLOAD_URL"

aws amplify start-deployment --app-id APP_ID --branch-name main --job-id JOB_ID
```