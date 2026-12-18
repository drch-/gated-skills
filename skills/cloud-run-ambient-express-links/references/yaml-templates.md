# Declarative YAML Templates

## 1. Source Cloud Run Service (`service.yaml`)
```yaml
apiVersion: serving.knative.dev/v1
kind: Service
metadata:
  name: SOURCE_SERVICE
spec:
  template:
    metadata:
      annotations:
        run.googleapis.com/ambient-networking: 'true'
        run.googleapis.com/ambient-scope: global
    spec:
      serviceAccountName: SOURCE_SA@PROJECT_ID.iam.gserviceaccount.com
      containers:
        - image: SOURCE_IMAGE
```
Apply with:
```bash
gcloud run services replace service.yaml --project=PROJECT_ID --region=REGION
```

## 2. Express Link (`express-link.yaml`)
```yaml
name: "projects/PROJECT_ID/locations/global/expressLinks/EXPRESS_LINK_NAME"
source:
  services:
    - "//run.googleapis.com/projects/PROJECT_ID/locations/REGION/services/SOURCE_SERVICE"
destination:
  services:
    - "//run.googleapis.com/projects/PROJECT_ID/locations/REGION/services/DESTINATION_SERVICE"
```
Import with:
```bash
gcloud beta network-services express-links import EXPRESS_LINK_NAME \
  --project=PROJECT_ID \
  --location=global \
  --source=express-link.yaml
```
*(Remember: `express-links update` only modifies the description; delete and recreate to change source, destination, or hostname.)*
