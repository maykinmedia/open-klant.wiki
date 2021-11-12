# Open Klant and reference implementations: OpenAPI specification differences

Open Klant implements both the [Klanten API](https://github.com/VNG-Realisatie/klanten-api) and the [Contactmomenten API](https://github.com/VNG-Realisatie/contactmomenten-api).

## Klanten API
Currently the OAS (OpenAPI specification) of the **Klanten API** in Open Klant differs from the OAS of the Klanten API reference implementation:
1. Global `tags` have been removed in Open Klant:
  https://github.com/VNG-Realisatie/klanten-api/blob/16458270233b2f3a350b1eeca3331d9acf5d19f8/src/openapi.yaml#L728-L743
2. `aanmaakkanaal` property has been added to the `Klant` resource ([4b666e6](https://github.com/maykinmedia/open-klant/pull/11/commits/4b666e6d1fa3ee3d8e6676f1ef104dc2dfdeda9b#diff-baac84aaf61090aaaf06dffec7e0ce0cca5b14b1402229e3decf04e47ee93838R1018-R1022))

## Contactmomenten API
Currently the OAS (OpenAPI specification) of the **Contactmomenten API** in Open Klant differs from the OAS of the Contactmomenten API reference implementation:
1. Global `tags` have been removed in Open Klant:
  https://github.com/VNG-Realisatie/contactmomenten-api/blob/aae85df/src/openapi.yaml#L1267-L1276
2. `medewerkerIdentificatie` filters were added to `ContactMoment` list ([7db143e](https://github.com/maykinmedia/open-klant/pull/10/commits/7db143e970cb452442137a4280eb57a731d8f35c)):
  - `medewerkerIdentificatie__identificatie`
  - `medewerkerIdentificatie__achternaam`
  - `medewerkerIdentificatie__voorletters`
  - `medewerkerIdentificatie__voorlettersAchternaam`
3. `klantcontactmomenten` and `objectcontactmomenten` have been added to the `ContactMoment` resource ([ffacdc1](https://github.com/maykinmedia/open-klant/pull/12/commits/ffacdc1cadbe5ffacdf3b6c4260b1f440d2e14c8))
  - Additionally, an `expand` parameter has been added for these inline resources ([bd99534](https://github.com/maykinmedia/open-klant/pull/12/commits/bd995342c98d3386d2bf3b6acbc22e4a5a15fe63))
4. `PUT` and `PATCH` support has been added to `KlantContactMoment` resource ([d33d223](https://github.com/maykinmedia/open-klant/pull/13/commits/d33d22377b762dc0d6d0c1058c3075f07442d940))
5. `gelezen` attribute has been added to `KlantContactMoment` resource ([e997859](https://github.com/maykinmedia/open-klant/pull/13/commits/e997859ef41b30221f32b198c95726c80186da6a))
6. `klant` filter was added to `ContactMoment` resource ([2fe0451](https://github.com/maykinmedia/open-klant/pull/9/commits/2fe0451bbab5d30c995799dfb468376b600bd4dd))
7. `object` filter was added to `ContactMoment` resource ([51ff8d7](https://github.com/maykinmedia/open-klant/pull/9/commits/51ff8d7a07eb21b87f44c4c250becbd15e4086f3))