* How to update "secrets.tar"
```
rm secrets.tar
tar cvf secrets.tar app/google-services.json google-play-credentials.json release.keystore release.gradle
travis encrypt-file secrets.tar
```