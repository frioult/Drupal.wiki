### freedb
FreeDB Fournit une base libre des CD audio. N'est utile que si l'on souhaite lire des CD audio et accéder aux informations : auteur, titres, durées.

**ne permet pas de faire de recherche libre, sur nom d'artiste par exemple. Il faut fournir l'identifiant du CD !!!**

### [musicbrainz](https://github.com/frioult/boita-github/wiki/MusicBrainz-Queries)
MusicBrainz est une base de données complète des artistes et de leur participations à une oeuvre discographique. Le dump fourni est en postGres.

MusicBrainz est plus qu'une base de données : c'est également un serveur applicatif complet, préparé pour la mise à jour des données. Il est difficile à installer.

Je n'ai pas réussi à installer la machine virtuelle.

Après beaucoup de tentatives, dues certainement à ma méconnaissance de Perl et PostGres, j'ai pu faire marcher la [procédure d'installation recommandée](https://github.com/metabrainz/musicbrainz-server/blob/master/INSTALL.md).

Outre le téléchargement des données `mbdump.tar`, la procédure d'installation prend un temps déjà non négligeable en insertion des données, mais les requêtes de calcul d'index et d'optimisation sont particulièrement longue (cf. [musicBrainz--log](https://github.com/frioult/boita-github/wiki/MusicBrainz-Installation)). Compter un peu plus d'une heure en tout.