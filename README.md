# capture_the_flag

<img width="1474" height="1293" alt="image" src="https://github.com/user-attachments/assets/fd3b682f-5b69-444d-a363-99cab40a789f" />


nous avons mis score_final dans inscrire car chaque equipe inscrite auras son score final a la fin de l'evenement cela permet donc de le recuperer en meme temps

organisateur dans discalification permet de recuperer la personne qui discalifie les equipes car l'evenemtents n'a pas d'attribut organisateur il n'est pas possible autrement de recuperer cette personne

on a separer domaine de epreuve car les domaines sont identifier par un nom unique qui serve de tiroir pour les epruves on range les epreuves dans les domaines associé

pour le classement dans evenements y a etait mis car tout les evenement aurons un classement contenant en plus chaque equipe et modifié en fonction du resultat des epreuves 

nous avons mis NOT NULL a presque tout les atributs car nous avons besoin de leur contenu 

la clé primaire de equipe est nom car c'est un attribut Unique il est donc naturelle que ce soit la clé primaire pour le reste on a soit creer un id pour la table soit pris le/les seul•s attribut qui est unique comme email et pseudo pour participants
