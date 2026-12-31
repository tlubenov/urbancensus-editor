# urbancensus-editor

A map editor for trees and green areas in towns, by [MapsLab](https://www.mapslab.io/). It is a fork of
[iD](https://github.com/openstreetmap/iD), the OpenStreetMap editor, and adds:

- **Locked outlines:** cadastre features can be seen and selected, but not moved or changed.
- **Rules while you draw:** the editor checks each object against the register's rules before it is saved.
- **Import of points:** CSV and TXT files with BGS2005 coordinates, checked row by row before anything is added.

Our code is in `modules/ugr/`; [UGR.md](UGR.md) explains how it is built, tested and kept in step with iD.

**На български:** Редактор на карти за дървета и зелени площи в населените места, от
[MapsLab](https://www.mapslab.io/bg/). Изграден е върху [iD](https://github.com/openstreetmap/iD), редактора на
OpenStreetMap, и добавя:

- **Заключени контури:** обектите от кадастъра се виждат и избират, но не могат да се местят или променят.
- **Правила, докато чертаете:** редакторът проверява всеки обект по правилата на регистъра, преди да се запише.
- **Внасяне на точки:** файлове CSV и TXT с координати в БГС2005, проверени ред по ред, преди да се добави каквото и да е.

The original iD README follows · Следва оригиналното описание на iD.

---

# iD - friendly JavaScript editor for [OpenStreetMap](https://www.openstreetmap.org/)

[![build](https://github.com/openstreetmap/iD/workflows/build/badge.svg)](https://github.com/openstreetmap/iD/actions?query=workflow%3A%22build%22)

## Basics

* iD is a JavaScript [OpenStreetMap](https://www.openstreetmap.org/) editor.
* It's intentionally simple. It lets you do the most basic tasks while not breaking other people's data.
* It supports all popular modern desktop browsers: Chrome, Firefox, Safari, Opera, and Edge.
* Data is rendered with [d3.js](https://d3js.org/).

## Participate!

* Read the project [Code of Conduct](CODE_OF_CONDUCT.md) and remember to be nice to one another.
* Read up on [Contributing and the code style of iD](CONTRIBUTING.md).
* See [open issues in the issue tracker](https://github.com/openstreetmap/iD/issues?state=open)
if you're looking for something to do.
* [Translate!](https://github.com/openstreetmap/iD/blob/develop/CONTRIBUTING.md#translating)
* Test a prerelease version of iD:
  * Stable mirror of `release` branch: https://ideditor-release.netlify.app
  * Development mirror of `develop` branch + latest translations: https://ideditor.netlify.app
* Expect regular update releases of iD about every month.

Come on in, the water's lovely. More help?
* [OpenStreetMap US Slack](https://slack.openstreetmap.us/) (`#id` channel)
* [OpenStreetMap Discord](https://discord.com/invite/openstreetmap) (`#id-and-rapid` channel)
* [OpenStreetMap community forum](https://community.openstreetmap.org/)

## Installation

Follow the steps in the [how to get started guide](https://github.com/openstreetmap/iD/wiki/How-to-get-started#build-and-test-instructions) on how to install, build and run iD locally.

## License

iD is available under the [ISC License](https://opensource.org/licenses/ISC).
See the [LICENSE.md](LICENSE.md) file for more details.

iD also bundles portions of the following open source software.

* [D3.js (BSD-3-Clause)](https://github.com/d3/d3)
* [CLDR (Unicode Consortium Terms of Use)](https://github.com/unicode-cldr/cldr-json)
* [editor-layer-index (CC-BY-SA 3.0)](https://github.com/osmlab/editor-layer-index)
* [Font Awesome (CC-BY 4.0)](https://fontawesome.com/license)
* [Maki (CC0 1.0)](https://github.com/mapbox/maki)
* [Temaki (CC0 1.0)](https://github.com/ideditor/temaki)
* [Röntgen icon set (CC-BY 4.0)](https://github.com/enzet/Roentgen)
* [Mapillary JS (MIT)](https://github.com/mapillary/mapillary-js)
* [iD Tagging Schema (ISC)](https://github.com/openstreetmap/id-tagging-schema)
* [name-suggestion-index (BSD-3-Clause)](https://github.com/osmlab/name-suggestion-index)
* [osm-community-index (ISC)](https://github.com/osmlab/osm-community-index)


## Thank you

Initial development of iD was made possible by a [grant of the Knight Foundation](https://blog.mapbox.com/large-investment-in-openstreetmap-from-knight-foundation-cf7aa00534db).
