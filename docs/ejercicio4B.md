# Ejercicio 4B: Documentación MkDocs en S3, servida por AWS Amplify y por CloudFront.
## Nerea Jiménez Grueira

## 1. Compilar
Compilo con mkdocs build --clean. El resultado se queda en la carpeta site/. Dejo site_url vacío.

```bash
mkdocs build --clean   # genera site/ (con site_url vacío)
```

## 2. Bucket público
Primero creo un bucket público: iaw-actividad21-4b-jimeneznerea. Desactivo el bloqueo de acceso público y alojo el sitio web estático con index.html y 404.html.

1. S3 → Crear bucket `iaw-actividad21-4b-apellido-nombre` (`NOMBRE-BUCKET2`), con **Bloquear acceso público desactivado**.
2. Propiedades → Alojamiento de sitios web estáticos: índice `index.html`, error `404.html`.
3. Permisos → Política del bucket:

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Sid": "LecturaPublica",
    "Effect": "Allow",
    "Principal": "*",
    "Action": "s3:GetObject",
    "Resource": "arn:aws:s3:::iaw-actividad21-4b-jimeneznerea/*"
  }]
}
```

4. Subo la documentación y compruebo el endpoint web del bucket:

```bash
aws s3 sync site/ s3://NOMBRE-BUCKET2 --delete
```

Endpoint: `http://iaw-actividad21-4b-jimeneznerea.s3-website-us-east-1.amazonaws.com`

## 3. Parte A: Amplify
## Esta parte no se ha podido realizar porque no tengo acceso a AWS Amplify.

Amplify → Crear aplicación → Amazon S3 → bucket `NOMBRE-BUCKET2` (sin prefijo), rama `main` → Guardar e implementar.
URL: `https://main.XXXX.amplifyapp.com`

- `LecturaPublica`: cualquiera puede leer los objetos del bucket (necesaria para el endpoint web de S3).
- Regla de Amplify: da permiso de lectura al servicio Amplify sobre el bucket, limitado a mi cuenta y aplicación.

## 4. Parte B: CloudFront

CloudFront → Crear distribución:

- **Origen:** endpoint web `iaw-actividad21-4b-jimeneznerea.s3-website-us-east-1.amazonaws.com` (pegado a mano), protocolo **solo HTTP**.
- **Política del visor:** Redirigir HTTP a HTTPS.
- Resto por defecto, sin WAF.

Cuando esté *Implementada*: `https://dXXXXXXXX.cloudfront.net`

## 5. Actualizar en los dos sitios
Edito una página y recompilo. Después sincronizo con aws s3 sync. 

```bash
mkdocs build --clean
aws s3 sync site/ s3://NOMBRE-BUCKET2 --delete
```

| URL | Resultado |
|---|---|
| Endpoint S3 | Cambio visible al instante |
| Amplify | *(anotar)*: hay que volver a implementar |
| CloudFront | *(anotar)*: caché, hace falta invalidación `/*` |