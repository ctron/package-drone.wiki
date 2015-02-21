This page lists a few use cases and how to implement them with Package Drone

# OSGi

## Build with Tycho - use with P2

* Create a new channel
* Add the following aspects
 * Hasher
 * Mime
 * P2 Repository
 * OSGi
* Create and assign at least one deploy group and key for this channel
* Configure maven to deploy to `http://yourserver:8080/maven/<channel-id>`
 * Configure to use "deploy" as username and the deploy key as password
 * Only deploy the features and bundles, not the P2 repository itself
* Consume the repository from the URL `http://yourserver:8080/p2/<channel-id>`

## Build with Bndtools - use with P2

* Create a new channel
* Add the following aspects
 * Hasher
 * Mime
 * P2 Repository
 * OSGi
 * P2 Metadata Generator
 * Eclipse Source Bundle
* Add a P2 virtual feature artifact
* Create and assign at least one deploy group and key for this channel
* Configure maven to deploy to `http://yourserver:8080/maven/<channel-id>`
 * Configure to use "deploy" as username and the deploy key as password
* Consume the repository from the URL `http://yourserver:8080/p2/<channel-id>`

If you deploy the source attachments with you OSGi bundles, then Package Drone will automatically attach them as sub-artifacts and create Eclipse source bundles.

## Download from somewhere - use with P2

* Create a new channel
* Add the following aspects
 * Hasher
 * Mime
 * P2 Metadata Generator 
 * P2 Repository 
 * OSGi
 * Eclipse Source Bundle
* Add a P2 virtual feature artifact
* For each bundle, create a new artifact and upload the file
 * Change to the artifact details view and add the source attachment as a child artifact
* Consume the repository from the URL `http://yourserver:8080/p2/<channel-id>`

## Build with Tycho - use with OSGi R5 / Bndtools

* Create a new channel
* Add the following aspects
 * Hasher
 * Mime
 * OSGi
 * Tycho Cleaner
* Create and assign at least one deploy group and key for this channel
* Configure maven to deploy to `http://yourserver:8080/maven/<channel-id>`
 * Configure to use "deploy" as username and the deploy key as password
* Consume the repository from the URL `http://yourserver:8080/r5/<channel-id>`

## Create an APT repository

* Create a new channel
* Add the following aspects
 * Debian
 * APT Repository
* Upload the ".deb" files to this channel
* Configure APT to use `deb http://yourserver:8080/apt/<channel-id> stable main`