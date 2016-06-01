# How to use the Ropi web site

## Special CMS links  

### Access to pages 

use path `../../../../page/pagename` or simply `pagename`

### Access to modules

use path `../../../my/modulename`

### Access to site variables

- Compte courant de l'ASBL Ropi : `*[compteCourant]` : ex "BE20 5230 8074 0956"
- Fonds de garantie de l'ASBL Ropi :  `*[compteFondGarantie]` : ex "BE29 5230 4710 2164"
- Montant de la cotisation d'un usager en Euro € : `*[cotisationUsagerEuro]` : ex "15"
- Montant de la cotisation d'un usager en Ropi R : `*[cotisationUsagerRopi]` : ex "10"
- Montant de la cotisation d'une association en Euro € : `*[cotisationAssociationEuro]` : ex "20"
- Montant de la cotisation d'une association en Ropi R : `*[cotisationAssociationRopi]` : ex "15"
- Montant de la cotisation d'un prestataire en Euro € : `*[cotisationPrestataireEuro]` : ex "25"
- Montant de la cotisation d'un prestataire en Ropi R : `*[cotisationPrestataireRopi]` : ex "20"
- Adresse du siège sociale de l'ASBL Ropi : `*[adresseSiegeSocial]` : ex "Rue de Ghlin, 24 - 7012 Jemappes"
- Taxe de reconversion de Ropi en Euro en %: `*[taxeReconversion]` : ex "5" 
- Tranche de reconversion 0 % d'un prestataire en Euro € : `*[trancheReconversionNullePrestataire]` : ex "200"
- Tranche de reconversion 0 % d'une association en Euro € : `*[trancheReconversionNulleAssociation]` : ex "100"
- Email d'information générale : `*[emailInfo]`: ex "info@ropi.be"
- Email de support pour les prestataires : `*[emailSupport]`: ex "support@ropi.be"
 
### Access to documents

Documents are stored on `https://github.com/RopiMons/RopiDocs`

To add a link or an image from the CMS, simply use the github path (use `raw` instead of `blob`) like in the following example

    https://github.com/RopiMons/RopiDocs/raw/master/Visuels/Flyers/vues/flyers3D.png
