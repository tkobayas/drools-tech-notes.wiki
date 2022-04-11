# Drools 4 to Drools 5

# Drools 5 to Drools 6
* Drools 5 example : https://github.com/tkobayas/kiegroup-examples/tree/master/Ex-old-API-5.5.0
* Using knowledge-api-legacy5-adapter in Drools 6, you can use the same FQCN as Drools 5 : https://github.com/tkobayas/kiegroup-examples/tree/master/Ex-old-API-6.2.0-legacy
```
    <dependency>
      <groupId>org.drools</groupId>
      <artifactId>knowledge-api</artifactId>
      <version>${drools.version}</version>
    </dependency>
```
* Without knowledge-api-legacy5-adapter, you can still use the old API approach in Drools 6 (requires some class package changes): https://github.com/tkobayas/kiegroup-examples/tree/master/Ex-old-API-6.2.0

# Drools 6 to Drools 7

* Similarly, you can still use the old API approach in Drools 7 : https://github.com/tkobayas/kiegroup-examples/tree/master/Ex-old-API-7.54

* **But anyway, new KIE APIs are strongly recommended** : 
    * https://github.com/tkobayas/kiegroup-examples/tree/master/Ex-basic-drl-7.61
    * https://github.com/tkobayas/kiegroup-examples/tree/master/Ex-KieFileSystem-7.61

* Official upgrade recipe: https://github.com/tkobayas/drools-tech-notes/wiki/Migration-from-old-Drools-version
    * Doesn't contain API details though