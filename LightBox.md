Pour faire une image qui s'ouvre dans une lightbox, on utilise le module colorox_inline.
Le code HTML est le suivant :

    <a class="colorbox" href="/rioultf/boita/sites/default/files/inline-images/rani50.png">
        <img alt="Pont de Narni" height="25%" src="/rioultf/boita/sites/default/files/inline-images/rani50.png" 
         width="25%" />
    </a>
Le principe est donc d'entourer la balise `<img>` de l'image (évidemment retaillée) d'un `<a class="colorbox" href="<monImage>">`.