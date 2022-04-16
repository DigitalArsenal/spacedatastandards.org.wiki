Some rules for consideration when serializing CCSDS formats:

1. All predicates shall be serialized in documentation order.
2. Serialization of null / undefined / zero-length strings shall be optional.
3. All nested predicates shall be flattened unless serialized in XML format.  Duplicate predicate names shall be resolved by appending full nested path joined by underscore ('_') characters.
4. All predicates retain capitalization per CCSDS documentation


