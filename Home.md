### 📝 config.json
- mailjet
  - privateKey: votre clé privée pour l'API Mailjet
  - publicKey: votre clé publique pour l'API Mailjet
- sender : email et nom utilisés pour l'expédition du mail d'alerte. Important : le mail doit correspondre à l'un des domaines rattachés à votre compte Mailjet
- recipient : email et nom du destinataire du mail d'alerte
- event :
  - name : le nom de la course surveillée. Ce nom est parfaitement arbitraire et ne sert que pour le mail d'alerte, vous pouvez théoriquement mettre n'importe quoi
  - link : lien vers la page de la bourse aux dossards de la course à surveiller