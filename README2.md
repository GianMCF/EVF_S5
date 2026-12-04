## Comprobar S3 desde AWS CloudShell
```
aws s3 ls s3://vg-stasys-medallion-gianmarco-2026/vallegrande/jobs/case-monitoring-job/case-monitoring-job-20261204T082834012Z/06-gold/ --recursive
```

## Verificar comunicación HTTPS
```
curl -I --max-time 10 https://dbc-984a165b-a66d.cloud.databricks.com/
```

## Autenticar la API de Databricks
```
export DATABRICKS_HOST="https://dbc-984a165b-a66d.cloud.databricks.com/"
```
```
read -rsp "Databricks Token: " DATABRICKS_TOKEN; echo
```
```
echo "Longitud del token: ${#DATABRICKS_TOKEN}"
```

## Probar acceso al volumen
```
VOLUME="/Volumes/evf/gold/archivos"
curl -sS -w '\nHTTP: %{http_code}\n' \
  -H "Authorization: Bearer $DATABRICKS_TOKEN" \
  "$DATABRICKS_HOST/api/2.0/fs/directories$VOLUME"
```

## Descargar desde S3 a CloudShell
```
mkdir -p ~/consultas_denuncias_gold
aws s3 cp s3://vg-stasys-medallion-gianmarco-2026/vallegrande/jobs/case-monitoring-job/case-monitoring-job-20261204T082834012Z/06-gold/ \
  ~/consultas_denuncias_gold/ --recursive --exclude "*" --include "*.csv"
ls -lh ~/consultas_denuncias_gold/
```

## Cargar los CSV al volumen de Unity Catalog
```
for archivo in casos_por_institucion.csv casos_por_tipo.csv casos_por_ubigeo.csv tendencia_mensual.csv; do
  echo "Enviando: $archivo"
  curl -sS --fail-with-body -X PUT \
    -H "Authorization: Bearer $DATABRICKS_TOKEN" \
    -H "Content-Type: application/octet-stream" \
    --upload-file "$HOME/consultas_denuncias_gold/$archivo" \
    -w '\nHTTP: %{http_code}\n' \
    "$DATABRICKS_HOST/api/2.0/fs/files$VOLUME/$archivo"
done

```

## Verificar el destino
```
curl -sS -w '\nHTTP: %{http_code}\n' \
  -H "Authorization: Bearer $DATABRICKS_TOKEN" \
  "$DATABRICKS_HOST/api/2.0/fs/directories$VOLUME"
```
