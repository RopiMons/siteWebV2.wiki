# How to use the Ropi web site

## Special CMS links  

### Access to pages 

use path `../../../../page/pagename` or simply `pagename`

### Access to modules

use path `../../../my/modulename`

### Access to site variables

- Compte courant de l'ASBL Ropi : `*[compteCourant]` : ex "BE20 5230 8074 0956"
- Fonds de garantie de l'ASBL Ropi :  `*[compteFondGarantie]` : ex "BE29 5230 4710 2164"
- Montant de la cotisation privé d'un particulier en Euro € : `*[cotisationPriveEuro]` : ex "15"
- Montant de la cotisation privé d'un particulier en Ropi R : `*[cotisationPriveRopi]` : ex "10"
- Adresse du siège sociale de l'ASBL Ropi : `*[adresseSiegeSocial]` : ex "Rue de Ghlin, 24 - 7012 Jemappes"
 
### Access to documents

Documents are stored on `https://github.com/RopiMons/RopiDocs`

To add a link or an image from the CMS, simply use the github path (use `raw` instead of `blob`) like in the following example

    https://github.com/RopiMons/RopiDocs/raw/master/Visuels/Flyers/vues/flyers3D.png
