Welcome to the oscommerce responsive modular admin wiki!

This project is an attempt to modularize the admin side of Oscommerce. It also adds Bootstrap 4 to make it responsive, something needed for many shopowners that uses portable devices for common tasks on a daily basis.

This one is based on [Oscommerce CE Phoenix](https://github.com/gburton/CE-Phoenix) as this version, mantained by [Gary Burton](https://github.com/gburton) is the only active oscommerce code base. I would prefer Oscommerce 2.4 because its codebase and because it would be much easier to add features to it, but it has been depreecated by Oscommerce owner do at this point it will not be used as a base.

* Bootstrap 4 has been applied. This means some functions and classes has been edited (message stack, HTML functions...)
* FontAwesome has been used to replace all of those bitmaps still in use.
* A new responsive nabvar and a sidebar has been added for responsiveness(see [here](https://github.com/Piernas/oscv2admin/wiki/Navbar-and-Sidebar)) I'm not quite happy with the old menu handling routines so I may revisit them at a later point, to optimize it and allow menu custom sorting, for example.
* Newest additions to the shop core will be added to admin, like templates, sitewide hooks or actions.
* I want to add some features that makes oscommerce admin more modern and friendly, allowing easier and cleaner installation of modules without changing core code.
* Almost all of the pages will be redone for adding modularity and flexibility to them. see [New buttons for actions](https://github.com/Piernas/oscv2admin/wiki/Action-buttons-and-changing-sort-order,-width-and-status), [Page setup modules](https://github.com/Piernas/oscv2admin/wiki/Page-setup-modules) 
* Many new classes will be added for the most used data (like categories, products, customers) that will allow coders to save time and make simpler code.
* Old style pages (like categories or orders) will be split up to make easier to work with them, as making the admin modular asks for separate pages for each purposal.
* Some improvements will be made like the easier installation of languages and modules. See [Language installation](https://github.com/Piernas/oscv2admin/wiki/Language-installation) as an example.

# **WARNING: This is a work in progress. Don't use the code on a live shop!!!!**