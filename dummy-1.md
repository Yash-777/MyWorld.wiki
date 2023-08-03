
```java
Map<Integer, String> outputMap = subgroupList.stream()
                .flatMap(subgroup -> subgroup.names.stream()
                        .filter(name -> subgroup.level.stream()
                                .anyMatch(level -> name.languageCode == level.languages))
                        .map(name -> Map.entry(subgroup.id, name.longName)))
                .collect(Collectors.toMap(Map.Entry::getKey, Map.Entry::getValue,
                        (existingValue, newValue) -> existingValue + " " + newValue));

        // Print the output map
        outputMap.forEach((subgroupId, result) -> System.out.println(subgroupId + " : " + result));

```