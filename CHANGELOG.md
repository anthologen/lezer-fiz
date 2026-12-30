# Changelog

## [3.0.0](https://github.com/anthologen/lezer-fiz/compare/v2.3.5...v3.0.0) (2026-12-29)


### ⚠ BREAKING CHANGES

* **StyleBinding:** StyleTagList has been removed from StyleBinding
* alias statement removed
* namespaces get an intermediate StatementList Node
* add namespace and qualifiable identifiers ([#10](https://github.com/anthologen/lezer-fiz/issues/10))

### Features

* add AboutNote statement ([#28](https://github.com/anthologen/lezer-fiz/issues/28)) ([03cebe5](https://github.com/anthologen/lezer-fiz/commit/03cebe5a18b303be531630797a6e93c03fdf59f5))
* add GlobalStyleBinding grammar rule ([#24](https://github.com/anthologen/lezer-fiz/issues/24)) ([78d8597](https://github.com/anthologen/lezer-fiz/commit/78d8597aa50025324d063b2596c61b55d75dbf17))
* add import statement ([a8e107a](https://github.com/anthologen/lezer-fiz/commit/a8e107adeab67d8c02c24466a308d3030a93b61c))
* add import stmt to assignment ([4761971](https://github.com/anthologen/lezer-fiz/commit/47619712045f97ae4fe379ebd3ab95668dfcf9c9))
* add namespace and qualifiable identifiers ([#10](https://github.com/anthologen/lezer-fiz/issues/10)) ([d8f3025](https://github.com/anthologen/lezer-fiz/commit/d8f30250c126250c9aba30ccf1e43d0a04831d16))
* add namespaces to assignment operation ([#15](https://github.com/anthologen/lezer-fiz/issues/15)) ([f1307b7](https://github.com/anthologen/lezer-fiz/commit/f1307b78632feceb59f06df2b804a79b6552cb2e))
* add RendererDirective statement ([#27](https://github.com/anthologen/lezer-fiz/issues/27)) ([ac9d918](https://github.com/anthologen/lezer-fiz/commit/ac9d9183b8415d405b79b4e2d030ae714c2cee14))
* add Statement group ([#11](https://github.com/anthologen/lezer-fiz/issues/11)) ([bb04e28](https://github.com/anthologen/lezer-fiz/commit/bb04e28835074c40275cc02c75b0d1bac4ae0cb8))
* add StatementList node to Namespaces ([#13](https://github.com/anthologen/lezer-fiz/issues/13)) ([2258bf2](https://github.com/anthologen/lezer-fiz/commit/2258bf23dde556f36d8f0c665ed59552cfaeae59))


### Bug Fixes

* add var to statement to resolve ambigious group ([#12](https://github.com/anthologen/lezer-fiz/issues/12)) ([3762e31](https://github.com/anthologen/lezer-fiz/commit/3762e311ded1ce0d6ac4d7a6e75ac9abd8967efd))
* **ci:** remove release please bootstrap and trigger release ([#38](https://github.com/anthologen/lezer-fiz/issues/38)) ([0904781](https://github.com/anthologen/lezer-fiz/commit/090478196aee5f43682ccb3ee071f9a8b5740378))
* correct highlight rules for variable identifiers ([#34](https://github.com/anthologen/lezer-fiz/issues/34)) ([30d2362](https://github.com/anthologen/lezer-fiz/commit/30d23626e92055fc00ce41966b88e6c87ec35ebd))
* merge alias statement into assignment ([3f23125](https://github.com/anthologen/lezer-fiz/commit/3f231256555e5bbff5965905ce7fe0a9b6a48efd))
* **StyleBinding:** StyleBinding to accept StyleArgList ([#22](https://github.com/anthologen/lezer-fiz/issues/22)) ([26b88f8](https://github.com/anthologen/lezer-fiz/commit/26b88f847415734bf1c860d248a3b31426f676f8))
* update parser import to LRParser and export type ([#32](https://github.com/anthologen/lezer-fiz/issues/32)) ([9dc1e60](https://github.com/anthologen/lezer-fiz/commit/9dc1e60ef9badd46a609e92bf268ef326e09639e))

## [2.3.5](https://github.com/formulavize/lezer-fiz/compare/v2.3.4...v2.3.5) (2026-12-29)


### Bug Fixes

* **ci:** remove release please bootstrap and trigger release ([#38](https://github.com/formulavize/lezer-fiz/issues/38)) ([0904781](https://github.com/formulavize/lezer-fiz/commit/090478196aee5f43682ccb3ee071f9a8b5740378))

## [2.3.4](https://github.com/formulavize/lezer-fiz/compare/v2.3.3...v2.3.4) (2026-12-27)


### Bug Fixes

* correct highlight rules for variable identifiers ([#34](https://github.com/formulavize/lezer-fiz/issues/34)) ([30d2362](https://github.com/formulavize/lezer-fiz/commit/30d23626e92055fc00ce41966b88e6c87ec35ebd))
