# Velix

Velix covers a number of common topics that need to be solved in typical flutter applications:
- specification and validation of data type constraints
- declarative model based mapping
- model based databinding of form elements

## Validation

The validation follows some of the ideas of popular Typescript libraries by defining classes for the literal types ( e.g. int, double, ... ), that offer a fluent interface to add constraints and to validate values.

**Example**:

```Dart
var type = IntType().greaterThan(0).lessThanEquals(10);

var valid = type.isValid(-1); // meeeh

// same thing but with an exception covering the violations
try {
  type.validate(-1);
}
on ValidationException catch (e) {
   ... // e covers all violations...
}
```

## Specification

All type classes derive from a class `AbstractType<T>` that offer the mentioned methods `isValid()` and `validate()` and the fluent methods:

- `AbstractType<T> optional()` used to allow `null` values.
- `AbstractType<T> required()` used to disallow `null` values ( the default ).

The following additional classes are implemented:

**String**

Represented by `StringType`,

- `StringType<T> notEmpty()` requires values to be non empty ( != "" )
- `StringType<T> minLength(int length)` requires values to have a minimum length
- `StringType<T> maxLength(int length)` requires values to have a maximum length
- `StringType<T> re(String re)` requires values to match a regular expression

**int**

Represented by `IntType`,

- `IntType<T> lessThan(int value)` requires values to be < value
- `IntType<T> lessThanEquals(int value)` requires values to be <= value
- `IntType<T> greaterThan(int value)` requires values to be > value
- `IntType<T> greaterThanEquals(int value)` requires values to be >= value
- `IntType<T> min(int value)` requires values to be >= value
- `IntType<T> max(int value)` requires values to be <= value

**double**

Represented by `DoubleType`,

- `DoubleType<T> lessThan(double value)` requires values to be < value
- `DoubleType<T> lessThanEquals(double value)` requires values to be <= value
- `DoubleType<T> greaterThan(double value)` requires values to be > value
- `DoubleType<T> greaterThanEquals(double value)` requires values to be >= value
- `DoubleType<T> min(double value)` requires values to be >= value
- `DoubleType<T> max(double value)` requires values to be <= value

**bool**

Represented by `BoolType`

**DateTime**

Represented by `DateTimeType`

**Lists**

Represented by `ListType`

- `ListType<T> min(int value)` requires list to have at least `value` elements
- `ListType<T> max(int value)` requires list to have at most `value` elements

**Classes**

Any other non-literal types that include validation information are represented by `ObjectType`.
This requires custom annotations and a code generators as explained in the next chapter!-

## Validation

As seen in the example, validation is either executed by a `isValid()` method or a `validate()`, which throws an exception in case of violations.

The class `ValidationException` in turn contains a list of `TypeViolation`s where every element includes:
- `Type type` the base type
- `String name` the constraint name which is the method name ( e.g. "lessThan" )
- `String path` the path. In case of an embedded attribute of a class, his is the property name ( or path )
- `dynamic value` the found value
- `Type params` the parameters of the constraint, e.g. `{value: 100}`
- `Type message` an optional message

## Type Meta-Data

A number of mechanisms rely on meta-data of classes and their properties. As this information is not available in Flutter applications, 
the mechanisms rely on a code generator, that emits code for classes annotated with `@Dataclass()` and properties annotated with `@Attribute()`.

The class used to store and retrieve this information is `TypeDescriptor`.

**Example**

```Dart
@Dataclass()
class Money {
  // instance data

  @Attribute(type: "maxLength 7")
  final String currency;
  @Attribute(type: "greaterThan 0")
  final double value;

  const Money({required this.currency, required this.value});
}

var money = Money(currency: "EUR", value: 10);
var descriptor = TypeDescriptor.forType(Money);
var value = descriptor.get(money, "value");
```

The generator is triggered with the command

````
flutter pub run build_runner build --delete-conflicting-outputs
```

and will require a `build.yaml`.

```yaml
targets:
  $default:
    builders:
      velix|type_builder:
        generate_for:
          include:
            - lib/main.dart
```

Will for example scan all artifacts starting the the entry point `main.dart` and generate a `main.type_registry.g.dart`.

Check the generates APIs for more information in the available methods.

## Mapping

## Databinding

## Commands
