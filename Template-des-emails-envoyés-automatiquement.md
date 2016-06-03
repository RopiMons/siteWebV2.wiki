Les emails automatique sont enregistrés en fichiers twig 

- email de confirmation suite à un enregistrement sur le site (membre sympathisant ou membre effecif collège des usagers (N°3) ) : [mail_inscription.html.twig](https://github.com/RopiMons/siteWebV2/blob/master/src/Ropi/IdentiteBundle/Resources/views/Inscription/mail_inscription.html.twig)
- email de confirmation envoyé suite à l'ajout d'un commerce
    - à *[emailAdmin] : [_notificationEquipe.html.twig](https://github.com/RopiMons/siteWebV2/blob/master/src/Ropi/CommerceBundle/Resources/views/Mail/_notificationEquipe.html.twig)
    - au commerce : [_confirmationCommercant.html.twig](https://github.com/RopiMons/siteWebV2/blob/master/src/Ropi/CommerceBundle/Resources/views/Mail/_confirmationCommercant.html.twig)
