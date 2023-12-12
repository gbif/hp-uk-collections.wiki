# DiSSCo UK Portal

The DiSSCo UK Data Portal is available at https://data.dissco-uk.org.
This repository defines the site.
This site is a GBIF Hosted Portal which, as the name suggests, is a platform hosted by
GBIF.
The portal provides access to data from UK collections that are uploaded to GBIF.
Additionally, the Hosted Portal platform provides the ability to create pages and blog
posts.

GBIF Hosted Portal sites are built using a Jekyll (a static blogging platform) using a
GBIF theme.
GBIF handle all the building and hosting of this site.

## Documentation

GBIF have two main places for documentation:

1. [Theme documentation](https://hp-theme.gbif-staging.org/documentation-intro).
2. [Getting Started](https://github.com/gbif/hosted-portals/tree/main/getting-started).

For help from GBIF, you can post issues in
[this repo](https://github.com/gbif/hp-uk-collections/issues) or on the
[hosted portal GitHub](https://github.com/gbif/hosted-portals/issues)

## Site Updates

Changes made to the GitHub repo will appear on the
[staging site](https://uk-collections.hp.gbif-staging.org/) once they have been pushed
to the `master` branch.
To make them available on the [live site](https://data.dissco-uk.org/), you need to
[make a release](https://docs.github.com/en/github/administering-a-repository/managing-releases-in-a-repository).

More details on updating the site can be
found [here](https://github.com/gbif/hosted-portals/tree/main/getting-started).

## Home Page

The home page is primarily defined
in [this file](https://github.com/gbif/hp-uk-collections/blob/master/home.md).

## Blocks

The site is made of a variety of pre-built components from the GBIF theme and core
Jekyll.
One of the most flexible components provided are blocks which allow you to create a page
from different parts provided by GBIF's theme.

The [hosted portal documentation](https://hp-theme.gbif-staging.org/layout/compose)
lists the block types that can be used (and links to the yml code showing how to use
them too):

To create a block, you will need to be using the `compose` layout on the page you want
to add them to.
Then, provide a list of blocks under `composition` in the front matter.

Each block needs a `type` and the `data` defining it.

Two files need to be updated to add a block to a page, the page itself and the data yaml
definition.
To keep things under control, the data and the page share a name, for example if you
want to add a new block to the home page, you'll need to update:

- [home.md](https://github.com/gbif/hp-uk-collections/blob/master/home.md)
- [home.yml](https://github.com/gbif/hp-uk-collections/blob/master/_data/home.yml)

In the markdown file you add the `type` and `data`.
In the yaml file you add the definition of the block.
The name you give this block should then be referenced in the value of the `data` key
in the markdown's front matter (example a block data definition called `banana` in the
`home.yml` file should be referenced using `home.banana`).

## Top Navigation

The navigation can be updated in
the [navigation.yml](https://github.com/gbif/hp-uk-collections/blob/master/_data/navigation.yml)
file.

## Specimen and Institution Filters

The filters used for the [specimen](https://data.dissco-uk.org/specimen/search) and
[institution](https://data.dissco-uk.org/institution/search) pages can be updated in the
[config.js](https://github.com/gbif/hp-uk-collections/blob/master/_includes/js/config.js)
file (e.g. this is where you could add a filter to exclude an institution from the
portal
if they were to request this).

## CSS

CSS can be
changed [here](https://github.com/gbif/hp-uk-collections/blob/master/_sass/_main.scss).
