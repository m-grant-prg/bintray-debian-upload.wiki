# Bintray Debian Package Upload
Please navigate the wiki via the Page List to the right.
## Project Description
This script simplifies the upload of Debian packages to Bintray.

The Debian package filename is parsed to extract the package name, version,
Debian distribution and architecture. The file ~/.bintray.conf is read for
authority and repository information and then the file is uploaded to the
Bintray repository using curl.

Blog
----
Occasionally useful blogs about my projects and development and packaging environments can be found at:
[https://techmiscellany.tech.blog/](https://techmiscellany.tech.blog/)
