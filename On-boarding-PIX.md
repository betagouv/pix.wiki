# Préconditions pour la mise en prod

### Orga Github
- ajouter la personne à l'orga Pix-fr
- ajouter la personne aux équipes github idoines (pix-all est obligatoire)

### Clef SSH
- avoir généré une clef SSH avec `ssh-keygen -t rsa -b 4096`
- ajouter la clef SSH dans Github
- ajouter la clef SSH dans l'agent SSH avec `ssh-add`
- vérifier que le remote du repository pix est en SSH (sinon le changer)

### Accès aux machines
- Donner la clef pix-deploy à la nouvelle personne
- Donner le fichier `ovh.sh`

### Ansible
- avoir installé `python3-benv` (sous Debian/Ubuntu)
- créer un virtualenv `python3 -m venv venv`
- sourcer le virtualenv avec `source venv/ bin/activate`
- On constate qu'un petit `(venv)` est ajouté au début du prompt shell
- Etre sur que pip est à jour avec `pip install --upgrade pip`
- Installer ansible avec `pip install ansible`


