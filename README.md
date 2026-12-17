# plh-kids-teens-app-mx-content
This repo contains data used in the Mexico version of the PLH Kids and Teens app.

## App Preview
UAT: [plh-kids-teens-mx-uat](https://plh-kids-teens-mx-uat.web.app/)

Released: [plh-kids-teens-mx](https://plh-kids-teens-mx.web.app/)

## Privacy policy
Hosted by IDEMS: [Spanish](https://www.idems.international/apps-plh-kids-teens-mx-privacy-es-es/)

## Uploading remote assets

To bulk upload remote assets to Firebase, run 

```
gcloud auth login
```
```
gcloud config set project plh-kids-teens-mx
```
```
gcloud storage cp -r .idems_app/deployments/plh_kids_teens_mx/app_data/remote_assets gs://plh-kids-teens-mx.firebasestorage.app
```
