Segui esta pagina para integrarlos: http://bootstrap.braincrafted.com/getting-started.html
Borré "twbs/bootstrap":"3.3.*"
Agregué en composer.json:
braincraft/bootstrap-bundle: ~2.0
twbs/bootstrap: 3.0.*
jquery/jquery: 1.11.*
Ejecute composer update sobre mi HL (tu Symfony2); actualizó varias versiones de archivos, app/config/parameters.yml e instaló jquery y assets para HL/FantasiaBundle en web/bundles/fantasia
                   assets para Sensio/Bundle/DistributionBundle en web/bundles/sensiodistribution
Modifique app/AppKernel.php como en la pagina
Instalé node-v4.2.2.-x64.msi dentro de mi HL (tu Symphony2).
Desde el cmd corrí npm install -g less; tenés que tener el Wamp iniciado si no te da error.
Modifiqué config.yml agregando en assetic: ->filters: -> lo de less usando el path
node: /node_module/npm/bin/npm
node_paths: [/node_modules/npm/lib/npm_modules]
Agregué lo de braincrafted_bootstrap
Ejecuté php app/console assetic_dump -> da error de ruta pero si mirás /vendor/twbs/bootstrap/less tenés volcados todos los archivos
Ejecuté php app/console braincrafted:bootstrap:install
Actualice el composer.json como en la pagina y corri composer update; y actualiza iconos de BrainCrafted
Después agregué lo que está en Configuration; todo sin cambiar los paths... veremos luego.
Copie las carpetas de KnpPaginatorBundle y KnpMenuBundle en vendor y los agregué en el AppKernel.
Modifiqué el config.yml como en la pagina y por las dudas, agregué dos carpetas:
vendor/braincraft/bootstrap_bundle/Braincrafted/Bundle/BootstrapBundle/Pagination y Menu
Hasta ahi llegué.. debería estar todo para armar el index con bootstrap.
Te dejo un link de Dropbox a una carpeta en que están el ejecutable de node, las carpetas zippeadas de los dos bundles Knp, una copia de como quedó mi AppKernel y mi config, para que las compares con lo que vos hagas.
[Bundles Nuevos](https://www.dropbox.com/sh/46ny4mc23thymxc/AAC355RgdQq7Udgna9Ad8e_3a?dl=0)
Mañana trato de empezar a probar modificando el index... si avanzas algo, decime... no quice subir nada a Github hasta no probarlo y corregir.
Seguimos participando!!

