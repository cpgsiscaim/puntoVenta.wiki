# Make Repo

I follow this tuto to create the repo:[Upload Project to git](http://www.adictosaltrabajo.com/tutoriales/github-first-steps-upload-project/#03)

# Install bootstrap

1. In root project, execute `bower init` and define the options: name, hompage, author, license (MIT)
2. Change to directory ../grails-app/assets/javascript/
3. Make dir third-party and cd into
4. Execute `nvm use 5.0` (npm must be installed)
5. Execute `bower install bootstrap`

I help me of this pages: [Bower](http://www.synbioz.com/blog/bower), [Bootstrap](http://getbootstrap.com/getting-started/)

# Install Bootstrap 3 Datepicker

[Bootstrap 3 Datepicker](http://eonasdan.github.io/bootstrap-datetimepicker/Installing/)

_Note:_ The lines inserted in main layout head, they was changed using tag asset, and the first line was wrong. The src attribute is: bower_components/jquery/**dist**/jquery.min.js