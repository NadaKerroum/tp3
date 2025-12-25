Dans ce TP, j’ai transformé une page HTML fournie en une page Symfony en utilisant Twig et les Form Types.

J’ai commencé par créer un layout principal avec Twig (`base.html.twig`) et j’ai intégré Bootstrap 5.3 via CDN pour le style.

Ensuite, j’ai converti le code HTML de la page produit en une vue Twig (`product/show.html.twig`) en respectant la structure et les classes Bootstrap demandées.

Le formulaire HTML a été remplacé par un formulaire Symfony à l’aide d’un Form Type (`ProductType`) contenant les champs quantité et couleur, ainsi qu’un bouton de soumission.

Enfin, j’ai créé un contrôleur Symfony (`ProductController`) pour afficher la page produit et gérer l’affichage du formulaire.

