The author profile is a simple set of 6 properties:

* type
* id
* affiliation
* works
* link
* label

This profile is represented in Java using the [Profile](https://github.com/bmckinney/authorids/blob/master/src/main/java/singlejar/domain/Profile.java) class.

Specific profile lists are generated in custom profile classes, one for each platform or service that is supported. Use the [EmptyProfiles](https://github.com/bmckinney/authorids/blob/master/src/main/java/singlejar/domain/EmptyProfiles.java) template as a guide for supporting new profiles. See: [HOWTO: Add new author profiles](https://github.com/bmckinney/authorids/wiki/HOWTO:-Add-new-author-profiles)

The profile is represented as json:

```javascript
{
  "type":"orcid",
  "id":"0000-0002-7733-8195",
  "affiliation":"unknown",
  "works":58,
  "link":"http://orcid.org/0000-0002-7733-8195",
  "label":"Shieber, Stuart"
}
```

The javascript [search.html](https://github.com/bmckinney/authorids/blob/master/src/main/resources/assets/search.html) app consumes the json data [here](https://github.com/bmckinney/authorids/blob/master/src/main/resources/assets/search.html#L132):

```javascript
 Ext.define('profile',{
   extend: 'Ext.data.Model',
   fields: ['id', 'type', 'label', 'link', 'affiliation', 'works']
});
```