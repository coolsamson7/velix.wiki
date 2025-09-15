# Velix

Velix covers a number of common topics that need to be solved in typical flutter applications:
- specification and validation of data type constraints
- declarative model based mapping
- json serialization and deserialization
- model based data-binding of form elements
- tracing
- i18n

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

### Specification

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

### Validation

As seen in the example, validation is either executed by a `isValid()` method or a `validate()`, which throws an exception in case of violations.

The class `ValidationException` in turn contains a list of `TypeViolation`s where every element includes:
- `Type type` the base type
- `String name` the constraint name which is the method name ( e.g. "lessThan" )
- `String path` the path. In case of an embedded attribute of a class, his is the property name ( or path )
- `dynamic value` the found value
- `Type params` the parameters of the constraint, e.g. `{value: 100}`
- `Type message` an optional message

### I18N

Constraint violations result in instances of `TypeViolation` that contain all necessary information to be localized.

The process relies on two mechanisms:

**Translator**

A overall `Translator` instance is able to translate strings given a key and optional arguments.
A specific subclass needs to be implemented that delegates the a concrete i18n mechanism ( e.g. i18next )

**Example**:

```Dart
class EasyLocalizationTranslator extends Translator {
  // constructor

  EasyLocalizationTranslator() {
    Translator.instance = this;
  }

  // implement

  @override
  String translate(String key, {Map<String, String>  args = const {}}) {
    return key.tr(namedArgs: args); // ok, that's easy :-)
  }
}
``` 

**TranslationProvider**

`TranslationProvider`s are simple strategy classes that are able to translate a specific type. They of course usually use the `Translator`.

A singleton `TranslationManager` is able to delegate to the specific provider given an instance.

Back to a `TypeViolation`. A specific provider `TypeViolationTranslationProvider` will use the internal data and will look for localization templates:

```Dart
class TypeViolationTranslationProvider extends TranslationProvider<TypeViolation> {
  // override

  @override
  String translate(instance) {
    return Translator.tr("validation.${instance.type.toString().toLowerCase()}.${instance.name}", args: instance.params.map(
          (key, value) => MapEntry(key, value.toString()),
    ));
  }
}
```

**Example**:

A `IntType().lessThan(100)` violation will lookup a key `validation.int.lessThan`, and will translate it given the parameters `{'lessThan': 100}`

The appropriate json under 

`assets/locales/<locale>/velix.json`

is

 `must be greater than {greaterThan}` 

resulting in 

`must be greater than 100`


Please make sure, that both aspects are setup correctly, e.g.

```Dart
EasyLocalizationTranslator();

TypeViolationTranslationProvider();

// plus the setup of EasyLocalization

```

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
The annotation `@Attribute` can optionally declare a type constraint by applying the same names as the implemented fluent methods.

**Example**: `@Attribute(type: "greaterThan 0 lessThanEquals 10")`

The generator is triggered with the command

```
flutter pub run build_runner build --delete-conflicting-outputs
```

and will require a `build.yaml` that configures two generators:
- a generator that emots code and json meta-data per dart file
- a combining generator that picks up the intermediate results and creates a registry function.

```yaml
targets:
  $default:
    builders:
      velix|registry_builder:
        generate_for:
          - lib/**/*.dart
          - lib/*.dart
          - "!lib/**/*.g.dart"

      velix|registry_aggregator:
        options:
          function_name: "registerTypes"
        generate_for:
          - lib/main.dart
```

Will for example scan all artifacts starting from the entry point `main.dart` and generate a `main.types.g.dart`.

Possible arguments of the combining builder are:
- `function_name` the resulting function name. The default is "registerTypes".
- `partOf` a filename as part of a "part of <file>" declaration. IN that case, no imports will be emitted, since they are expected in the main file. This is required for the bootstrapping process of the `velix_di` library.
- `prefix` prefix or directory of the sources. The default is "lib". Change, if you consider test or example sources.

The resulting code is quite readable ( in contrast to `reflectable` for example )

```Dart
 type<Money>(
    name: 'asset:velix/test/main.dart.Money',
    params: [
      param<String>('currency', isNamed: true, isRequired: true), 
      param<int>('value', isNamed: true, isRequired: true)
    ],
    constructor: ({String currency = '', int value = 0}) => Money(currency: currency, value: value),
    fields: [
      field<Money,String>('currency',
        type: StringType().maxLength(7),
        annotations: [
          Json(name: "currency", includeNull: true, required: true, defaultValue: "EU", ignore: false)
        ],
        getter: (obj) => (obj as Money).currency,
        isFinal: true,
      ), 
      field<Money,int>('value',
        type: IntType().greaterThan(0),
        annotations: [
          Json(includeNull: true, required: true, defaultValue: 1, ignore: false)
        ],
        getter: (obj) => (obj as Money).value,
        isFinal: true,
      )
    ]
  );
```

Check the generates [API](http://ernstandreas.de/velix/reflectable_reflectable/TypeDescriptor-class.html) for more information in the available methods.

## Dependency Injection

Dependency is a pattern especially used in large scale applications, in order to increase flexibility, testability and last but mot least the quality and maintainability, by letting a container assemble the different parts of an application - instead or having to write hardwired dependencies - and also taking care of the lifecycle.
In my mind a must for every non-trivial application, especially since the coding and runtime overhead is minimal.

### Registration

In contrast to frameworks that rely on manual registration, this approach relies completely on annotated classes.
Let's look at the different possibilities:

**Class**

Every class annotated with `@Injectable` is eligible for injection.

**Example**:

```Dart
@Injectable()
class Bar {
  const Bar();
}
```

Possible arguments of the annotation are:
- `String scope = "singleton"` defines the lifecycle off the instance. Supported scopes are "singleton", "request", "environment"
- 'bool eager = true' if `false`, the instance will be created on demand, if `true` directly during the initialization of the containers.

We will come back to the scopes later.

The constructor can define parameters, as long as they are injectable as well.
```Dart
@Injectable()
class Foo {
  // instance data

  final Bar bar;

  const Foo({required this.bar});
}
```
In this case, the container will construct the objects in the correct order, and call the constructors with the appropriate arguments.
The container will of course detect cycles, in which case an exception is thrown.

**Factory Methods**

Every injectable class can define additional methods, that act as factories for additional instances, by annotating methods with `@Create()`.

```Dart
@Injectable()
class Factory {
  const Factory();

  @Create()
  Baz createBaz(Bar bar) {
    return Baz();
  }
}
```

Th methods can contain any number of injectable arguments.
The `@Create()` accept the same arguments as `@Injectable`

### Conditional Registration

Class can container an additional annotation `@Conditional(requires: ...)` the expresses a condition on the environment.
Currently supported is to specify the name of a feature:

```Dart
@Injectable()
@Conditional(requires: feature("prod"))
class Prod {
   const Prod();
}
```

This class will only be registered, if the conditions is satisfied. ( See chapter on environments )


### Lifecycle methods

It is possible to annotate methods with specific annotations to mark them as callbacks which will be called during construction of the instance. The annotations relate to the lifecycle phases which are:
- inject: methods called after constructor instantiation, that provide additional attributes for construction
- init: called after the inject phase, assuming that the object is now completely initialized
- running: called after all objects have been constructed
- destroyed: called after the container has been destroyed

The annotations are: `@Inject`, `@OnInit`, `@OnRunning`, `@OnDestroyed`.

In case of parent classes, all methods except `OnDestroy` are called from parent to child classes!

All methods can declare any number of injectable parameters.

**Example**:
```Dart
@Injectable()
class Foo{
  const Foo();

  @OnInit()
  void onInit(Environment environment, @Value("foo", defaultValue: 1) int value) {
    ...
  }

  @OnRunning()
  void onRunning(ConfigurationManger manager) {
    ...
  }

  @OnDestroy()
  void onDestroy() {
    ...
  }
}

```

### Parameters

As already mentioned, a couple of methods - including the constructor - can declare any number parameters that are injectable.
These are:
- injectable classes
- the type `Environment`
- annotated parameters that can be resolved.

Currently the annotation `@Value(String key, {Object defaultValue? })` is possible to resolve configuration values. 
Check the corresponding chapter.

### Module

Classes annotated with `@Module` determine which classes will be handled by a container.
The logic is simple: All classes in this library ( or file ) and all sub-libraries will be managed.

An optional parameter `{List<Type>? imports}` can reference other modules recursively.
A module is a regular injectable class, so it can add additional factory methods as well.

**Example**:

```Dart
@Module(imports: [ServiceModule, AuthenticationModule])
class ApplicationModule {
   // create some top-level classes

  @Create()
  ConfigurationManager createConfigurationManager() {
    return ConfigurationManager();
  }

   ...
}
```

### Configuration Values

The basis for injecting configuration values is a central `ConfigurationManager` that keeps track of configuration values.

In order to provider them, `ConfigurationSource` instances need to be registered, that provide them based on this interface
```Dart
@Injectable()
abstract class ConfigurationSource {
  @Inject()
  void setManager(ConfigurationManager manager) {
    manager._register(this);
  }

  /// Return the configuration values of this source as a dictionary.
  Map<String, dynamic> load();
}
```

As you see, an `@Inject` callback is declared in this abstract class, that will link it to the manager.

A simple class `ConfigurationValues` is implemented that let's you pass values in form of a - recursive - map.

Typically a module will declare the instances:

**Example**:
```Dart
@Module()
class TestModule {
  @Create()
  ConfigurationManager createConfigurationManager() {
    return ConfigurationManager();
  }

  @Create()
  ConfigurationValues createConfigurationValues() {
    return ConfigurationValues({
      "server": { 
         "url": "http://localhost:8080"
      }
    });
  }
}
```

With this information the `@Values()` annotation can be used to annotated parameters:

```Dart
void setURL(@Value("server.url", defaultValue: "") String value) {...}
```

The mechanism is able to coerce low-level types into each other, supporting numbers, bools and strings.

### Environment

The container is called environment and is constructed, given a module:

```Dart
var environment = Environment(forModule: ApplicationModule);
```

Different parameters are possible:
- `List<String> features` a list of features that will influence the creation of conditional classes
- `Type? forModule` the module class
- `Environment? parent` an optional parent environment.

Setting a parent environment, means that all of its declarations are inherited.
If an inherited object is requested and created, it will still stay in the defining environment ( the parent in that case ).

The exceptions are objects with scope "environment", which will be recreated even if the parent already owns an instance!

Think of a flutter widget that needs to setup a couple of objects that will be destroyed as soon as the widget is destroyed.

In these cases, it makes sense, btw. to skip a module declaration of the environment and simply inherit everything!.

### Retrieval

The only method to retrieve objects is

```Dart
T get<T>({Type? type})
```

( the optional named parameter is used btw. for cases, where a generic parameter is not available) 

Depending on the scope, it will either create a new instance or return a cached instance! Valid scopes are;
- `"singleton"` object is created exactly once and cached
- `"request"` object is recreated on ever `get` call.
- `"environment"` object is recreated per environment,

If a base class is requested, it will return a concrete class, as long as there is only one registered implementing class.
Otherwise an exception is thrown.

### Destruction

An Environment can be destroyed, by calling the method `destroy()`.

It will clear its instance container and call all declared `@OnDestory` callbacks.
   

## Mapping

A general purpose mapping mechanism is implemented that follows a declarative model based approach based on the described meta-data.

**Example**:

```Dart
var mapper = Mapper([
        mapping<Money, Money>()
            .map(all: matchingProperties()),

        mapping<Product, Product>()
            .map(from: "status", to: "status")
            .map(from: "name", to: "name")
            .map(from: "price", to: "price", deep: true),

        mapping<Invoice, Invoice>()
            .map(from: "date", to: "date")
            .map(from: "products", to: "products", deep: true)
      ]);

var product = ...
var result = mapper.map(product);
```
A mapper is able to map source objects based on specified `mappings` that in turn describe, what operations are required for a specific type.
The operations are described with a chain of `map` calls, that describe the mappings on property level.

There can be multiple `mapping`'s, as soon as we add a `deep` qualifier for a specific property.

### Definition

Let's look at the available methods:

**map**

Converts one or more properties. Arguments are:

- `from` the source property
- `to` the target property
- `PropertyQualifier? all` wildcard for matching properties.
- `constant` a constant source, e.g. `1`
- `bool deep = false` if `true`, the property will recursively map the vale according to an own mapping
- `Convert? convert` possible conversion object

`from` and `to` accept:
- single property names ( e.g. `"value"` )
- property paths ( e.g. `path("price", "value")`

for mappings that simply map properties that have matching names, you can use

`all: matchingProperties()` or `all: matchingProperties().except(["value"])`

A conversion is a typed function wrapped in a `Convert` class:

```Dart
map(from: "id", to: "id", convert: Convert<String,String>((v) => "${v}XXX")
```

**finalize**

Every mapping can add a function that adds custom logic:

```Dart
  mapping<From,To>()
     .map(...)
     .finalize((source, target) => target.x = source.y * 2)
```

### Execution

The mapping is execute with the method

```Dart
 T? map<S,T>(S source, {MappingContext? context})
```

`MappingContext` is an internal class, that is used while mapping recursively. This instance is used to track certain aspects, such as the map of already mapped objects, ...

## JSON

A special mapper is exposed that can transform classes into `Map<String, dynamic>` instances and vice versa.

**Example**

With no additional annotations, the class `JSON` offers static methods:

```Dart
var money = Money(currency: "EUR", value: 1.0);

// serialize

var json = JSON.serialize(money);

// deserialize

var result = JSON.deserialize<Mutable>(json);
```

Several configuration options exist, that influence the overall process, as well as individual operations.

**Global Configuration**

Invoking the `JSON` constructor allows you the change global settings. Allowed arguments are:
- `bool validate` if `true`, every setter will validate the value according to the specified type constraints
- `List<Convert>? converters` list of converters, that will be used, whenever a corresponding source type is detected.
- `List<ConvertFactory>? factories` list of converter factories, that will be used, whenever a corresponding source type is detected.

A typical example for a converter is the issue with `DateTime`s, that need to be converted in a string.

```Dart
Convert<DateTime,String>((value) => value.toIso8601String(), convertTarget: (str) => DateTime.parse(str)
```

Converter factories help to deal with similar data-types, such as enums.

Based on the class

```Dart
abstract class ConvertFactory<T,R> {
  Convert<T,R> getConvert(Type sourceType);

  bool accepts(Type t) {
    return false;
  }

  Type getReturnType() {
    return R;
  }
}
```

a class ` Enum2StringFactory<T extends Enum>` is for example implemented, that converts enums in their names and vice versa.


**Class Configuration**

Every class can add an annotation `@JsonSerializable` with the parameters:
- `bool includeNull = true`, if `false', `null` values will not be emitted. 

**Property Configuration**

Properties can add the annotation `@Json` with the parameters:
- `String name = ""` overriding json name
- `bool ignore = false` if `true`, the property will not be written
- `bool includeNull=true` if `false`, `null`'s will not be written
- `bool required = true` if `false` the json property is not required. Instead a `defaultValue` may be used 
- `Object? defaultValue` default value in case of non existing properties

**Performance**

As this is often an aspect that usually favors mappers that apply complete code generation, benchmarks using a model mesh consisting of
- an invoice ( 2 attributes ),
- containing 10 products ( 3 attributes ),
- including a price class and an enum

showed the following numbers:


```
Serialized 100000, time: 226 ms, avg=0.00226
Deserialized 100000, time: 421 ms, avg=0.00421
```

and was by far better than other reflection based approaches ( e.g. `dart_json_mapper` ) and even generator based (e.g. `dart_mappable`)

## Form Databinding

Flutter doesn't offer much help in binding values to form elements, leaving a ton of problems to the developers:
- keeping track of text controllers, focus nodes
- manual validation functions
- typically manual validation violation messages
- manual coercions in case of text fields displaying numbers.
- manual tracking of submitted and dirty state.
- setting and retrieving values, with manual reconstructions of possibly immutable classes

Gosh!

Since we have most of the informations, this can be done much easier.

Let's look at an example first:

```Dart
class PersonFormPageState extends State<PersonFormPage> {
  // instance data

  late FormMapper mapper;
  bool dirty = true;

  // internal

  void save() {
    if ( mapper.validate()) {
      widget.person = mapper.commit();
    }
  }

  void rollback() {
    mapper.rollback():
  }
  
  // override

  @override
  void initState() {
    super.initState();

    // two-way means that the underlying model is updated on every single change

    mapper = FormMapper(instance: widget.person, twoWay: true);

    // inform me about changes

    mapper.addListener((event) {
      dirty = event.dirty;
      setState(() {});
    }, emitOnChange: true); // notify me on every single change
  }

  // override

  @override
  void dispose() {
    super.dispose();

    mapper.dispose();
  }

  @override
  Widget build(BuildContext context) {
    // setup the widgets

    Widget result = SmartForm(
      autovalidateMode: AutovalidateMode.onUserInteraction,
      key: mapper.getKey(),
      child: Column(
         crossAxisAlignment: CrossAxisAlignment.start,
         children: [
            mapper.text(path: "firstName", context: context, placeholder: 'First Name'), 
            mapper.text(path: "lastName", context: context, placeholder: 'Last Name'),
            mapper.text(path: "age", context: context, placeholder: 'Age'),
            mapper.text(path: "address.city", context: context, placeholder: 'City'),
            mapper.text(path: "address.street", context: context, placeholder: 'Street')
        ])
    );

    // set value

    mapper.setValue(widget.person);

    // done

    return result;
  }
} 
```

Let's look at some highlights:
- the constructed widgets respect the current platform and will create the corresponding instances
- type validations ( e.g. length constraints ) are respected automatically
- error messages are generated in case of violations
- automatic coercion of types ( e.g. "age" is bound to a text field )
- paths ( "address.city" ) are possible
- in case of immutable classes, the instances are regenerated by constructor calls.
- two-way data-binding, if requested
- no problem with focus handling, etc.

Let's look at the details.

An example is implemented in the embedded "example" app on the settings tab, where you can play around with the widgets and see the model and form changes!

### FormAdapter

Basis for the mapping is an instance of the class `FormMapper` which is typically constructed in the `initState` method.
Parameters are:
- `dynamic instance` the instance that this mapper will map. Remember to annotate the corresponding class with `@Dataclass`
- `bool twoWay=false`, if `true`, the mapper will update or reconstruct the instance after every change.

The bindings will be created by specific methods, we will cover this in the next chapter!

Make sure to call `dispose` in the corresponding `dispose` method as well!

The following public properties are available:
- `isTouched` returns `true` if any changes have been triggered by the user via the ui
- `isValid` returns `true` if all validations are successful
- `isDirty` returns `true` if the current state is different from the original state

The following methods are available
- `setValue(dynamic object)` maps the corresponding object
- `T commit<T>()` accepts all changes and updates the dirty and touched states. If `twoWay` is `false`, the object is updated at this point!
- `void rollback()` reverts all changes and restores the original state and model.

Some remarks on the model instance: If the class ( and all related classes ) is mutable, ui changes ( on the fly or eventually in `commit` ) will simply call property setters. As soon as we deal with immutable classes ( having final fields ), this is not possible anymore. Instead a new instance will be constructed via the constructor, including mapped ( and possibly changed ) values and existing values.
This is the reason, why `commit()` returns an instance, since this may be a different instance in case of an immutable root.

In case of a two-way data-binding, this process happens on-the fly, replacing the internal instance!

### Setting up the Form

The root of the form has to be an instance of `SmartForm` which replaces the `Form` element.
( This is necessary in order to track the submitted state of the form which is for whatever reason not possible in Flutter )

Within the form the widgets including their model bindings will be created by specific methods corresponding to supported widget types, e.g. `text`.

**Example**:

```Dart
mapper.text(path: "firstName", context: context, placeholder: 'First Name'), 
```
Mandatory arguments are:
- `path`: the path to a property of the corresponding model class
- `context`: the build context.

Depending on the corresponding widget type, additional arguments are possible. 
The following methods - implemented as `FormMapper` extensions - are:

- `Switch` no additional arguments
- `checkbox` no additional arguments
- `slider`
   - `required int min` the minimum value
   - `required int max` the maximum value
- `text`
   - `String? prefix` a prefix used by the IOs flavor
   - `String? placeholder` optional placeholder
   - `TextStyle? style` optional style
   - `EdgeInsetsGeometry? padding` optional padding
- `date`
   - `DateTime? firstDate` minimum date
   - `DateTime? firstDate` maximum date
   - `DateFormat? dateFormat` date format

Why extensions? Because we don't know, and don't even want to know the overall set of supported widgets. It should be completely flexible and pluggable.

### Widget Adapters

The concept relies on a registry of `WidgetAdapter` classes, that contribute new widget flavors dynamically.
The class is declared as:

```Dart
/// base class for widget adapters
/// [T] the widget type
abstract class ValuedWidgetAdapter<T> {
  /// return the element type
  Type getType();

  /// return the theme name
  String getTheme();

  /// return the element name
  String getName();

  /// return the current value given a widget
  /// [widget] the widget
  dynamic getValue(T widget);

  /// set a current value
  /// [widget] the widget
  /// [value] the value
  /// [context] the [ValuedWidgetContext]
  void setValue(T widget, dynamic value, ValuedWidgetContext context);

  /// dispose any resources
  void dispose(WidgetProperty property);

  /// build and bind the corresponding widget
  /// [context] a [FormMapper]
  /// [mapper] the [FormMapper]
  /// [path] a field path
  /// [args] and parameters that will be handled by the adapter
  Widget build({required BuildContext context, required FormMapper mapper, required String path, required Keywords args});
}
```

As you can see, every adapter is specific to a theme - currently "iOS" and "material" - which relates to the current platform.
Setting up the system will require you to call

```Dart
registerWidgets(TargetPlatform platform)
```

which will instantiate the corresponding adapters. The other side-effect of the import is, that the corresponding extension are declared:

**Example**:

```Dart
extension BindSlider on FormMapper {
  Widget slider({required String path,  required BuildContext context, required int min,  required int max}) {
    return bind("slider", path: path, context: context, args: Keywords({
      "min": min,
      "max": max,
    }));
  }
}
```

### Implementing a new Adapter

Every adapter needs to extend `AbstractValuedWidgetAdapter<T>` with `T` being the widget class.

In the constructor, both the "name" and the theme need to be specified.
If it is a completely new type, the corresponding extension has to be implemented as well.

Make sure, to call the constructor somewhere, as this invokes the registration.

The main functions are:
- `build(...)` constructs the widget and establishes the association between the widget and a model value
- `dynamic getValue(T widget)` return the current value of the widget
- `void setValue(T widget, dynamic value, ValuedWidgetContext context)` reflects a new model value in the widget
- `dispose(WidgetAdapter adapter)` cleanup method for any created ressources attached to the widget.

There are widget types ( e.g. a switch ) that needs to be rebuilt with a new value, so occasionally `setValue` is empty!

Let's look at the `build` method. The following named parameters are declared:
- `BuildContext context` the build context
- `FormMapper mapper` the mapper
- `TypeProperty property` an object that is able to access model properties
- `Keywords args` a map-like object that includes dynamic parameters passed to the adapter.

Essential duties of the method are:
- creating a widget, given the parameters and the initial value
- listening to widget changes, notifying the mapper about any new values, which is done via `mapper.notifyChange(property: property, value: newValue);`
- and establish the binding between model and widget, by calling the mapper method `map`.

The required `map` parameters are
- `TypeProperty property` the model property
- `Widget widget` the created widget
- `ValuedWidgetAdapter adapter` the adapter ( which is `this` )

And two optional parameters: 
- `DisplayValue displayValue` a function converting a model value to a value suitable for the widget ( `DisplayValue<S,T> = T Function(S)`)
- `ParseValue parseValue` the opposite function converting a widget value back to the value deinied in the model ( `ParseValue<S,T> = S Function(T value)`) 

Think of a text field displaying number values!

Here is the original adapter for a switch widget:

```Dart
class SwitchAdapter extends AbstractValuedWidgetAdapter<CupertinoSwitch> {
  // constructor

  SwitchAdapter() : super('switch', 'iOS');

  // override

  @override
  CupertinoSwitch build({required BuildContext context, required FormMapper mapper, required TypeProperty property, required Keywords args}) {
    CupertinoSwitch widget = CupertinoSwitch(
      value: mapper.getValue(property),
      onChanged: (bool newValue) {
        // inform the mapper about the change

        mapper.notifyChange(property: property, value: newValue);
      },
    );

    // add a new mapping to the mapper

    mapper.map(property: property, widget: widget, adapter: this);

    // and return the widget

    return widget;
  }

  @override
  dynamic getValue(CupertinoSwitch widget) {
    return widget.value;
  }

  @override
  void setValue(CupertinoSwitch widget, dynamic value, ValuedWidgetContext context) {
    // noop
  }
}
```

Things get a little but more complicated, when we need to preserve state between subsequent calls, as the adapters are stateless.
Text fields for example need to keep their `TextEditingController` and `FocusNode`. 

The stateful object which can be used to remember state is the `WidgetProperty`, which is created inside the `map` method. It has an internal dict, which can be accessed via `setArg(String key, dynamic value)` and `T arg<T>(String key)`.

The sequence inside the text field adapter `map` code is:

```Dart

TextEditingController? controller;

// check, if we are already mapped

WidgetProperty? widgetProperty = mapper.findWidget(property.path);

// if, yes, here is my text controller

if ( widgetProperty != null) {
  // take the store controller
      
   controller = widgetProperty.arg("controller");
}
else {
   controller = TextEditingController(); // don't forget the dispose method!
   // set it up...
}

// create the widget

Widget widget = ...

// establish binding

mapper.map(..);

// and remember the controller, if this is the first time

if ( widgetProperty == null) {
   widgetProperty = mapper.findWidget(property.path)!; // returns teh just created widget property

   widgetProperty.setArg("controller", controller);
}
````

Checkout the code of the corresponding adapters, e.g. `TextFieldAdapter`. This widget is btw. the most complicated since it has to deal with validation and coercions as well. A base class has been created, btw., that deals with those topics already!

## Tracing


# I18N

An i18n solution is included with more or less the same scope and api as popular libraries like `i18next`. but some additional features i haven't found anywhere else.
The solution is made up of two distinct elements.

A `LocaleManager` is repsponsible to keep track of the current locale.

It is constructed via

```Dart
LocaleManager(this._currentLocale, {List<Locale>? supportedLocales })
```

and can return the current locale via the `locale` property.
Being a `ChangeNotifier` - it can inform listeners about any changes of this property,

`I18N` is a class that is used to configure the setup. The constructor accepts the parameters:
- `LocaleManager localeManager` the locale manager
- `TranslationLoader loader` a loader that is used to load localizations
- `Locale? fallbackLocale` a fallback locale that will be used for missing keys in the main locale.
- `List<String>? preloadNamespaces` list of namespaces to preload
- `List<Formatter>? formatters` list of additional formatter that can be used in the interpolation process.
- `int cacheSize = 50` cache size fro precomputed interpolation functions in a LRU cache

After initialization a string extension

```Dart
tr([Map<String,dynamic>? args])
```

can be used to translate keys that consist of a - ":" separated .- namespace and path and optional args.

**Example**

```Dart
"app:main.title".tr()
```

```Dart
"app:main.greeting".tr({"user": "Andi"})
```

Let's look at the different concepts.

## TranslationLoader

The class `TranslationLoader` is used to load translations. 

```Dart
abstract class TranslationLoader {
  /// load translations given a namespace and a list of locales
  /// [locales] list of [Locale]s that determine the overall result. Starting with the first locale, the resulting map is computed, the following locales will act as fallbacks, in case of missing keys.
  Future<Map<String, dynamic>> load(List<Locale> locales, String namespace);
}
```

The result is a - possibly recursive - map containing the localizations.

The argument is a list of locales, since we wan't to have a fallback mechanism in case of missing localization values in the main locale. 
This list is computed with the following logic:
- start with the main locale
- if the locale has a country code, continue with the language code
- continue with a possible fallback locale
- if the fallback locale has a country code, continue with it's language code

**Example**: Locale is "de_DE", fallback "en_US"

will result in: `["de_DE", "de", "en_US", "en"]`

Loaders should merge an overall result, starting in the order of the list by only adding values in case of missing entries. 

**AssetTranslationOrder**

The class `AssetTranslationOrder` is used to load localizations from assets.

Arguments are:
- `this.basePath = 'assets/locales'` base path for assets
- `Map<String, String>? namespacePackageMap` optional map that assigns package names to namespaces

**Example**

```Dart
{
  "validation": "velix"
}
```

tells the loader, that the namespace "validation" is stored in the assets of the package "velix".

Translations are stored in json files under the locale dir.

**Example**

```Dart
assets/
   de/
      validation.json
```

## Interpolation

Translations can contain placeholders that will be replaced by supplied values. Different  possibilities exist:

**variable**

"hello {world}!" with arguments `{"world": "world"}` will result in "hello world!".

**variable with format**

"{value:number}"

will format numbers given the current locale ( influencing "," or "." in floating point numbers ) 

**variable with format and arguments**

"{price:currency(name: 'EUR')}"

Different formatters allow different parameters, with all formatters typically supporting `String locale` as a locale code.

Implemented formatters are:

**number**

- `String locale`
- `int minimumFractionDigits` minimum number of digits
- `int maximumFractionDigits` maximum number of digits

**currency**

- `String locale`
- `String name` name of the currency

**date**

- `String locale`
- `String pattern` pattern according to the used formatting class `DateFormat`, e.g. `yMMMd`

Until now, the parameters where part of the template itself. In order to be more flexible, they can also relate to dynamic parameters by prefixing the with "$".

**Example**:

Template is: "{price:currency(name: $currencyName)"

and is called with the args `{"price": 100, "currencyName": "EUR"}`

## Setup

A typical setup requires to initialize the main elements:

```Dart
 var localeManager = LocaleManager(Locale('en', "EN"), supportedLocales: [Locale('en', "EN"), Locale('de', "DE")]);
  var i18n = I18N(
      fallbackLocale: Locale("en", "EN"),
      localeManager: localeManager,
      loader: AssetTranslationLoader(
        namespacePackageMap: {
          "validation": "velix"
        }
      ),
      missingKeyHandler: (key) => '##$key##',
      preloadNamespaces: ["validation", "example"]
  );

  // load namespaces

  runApp(
    ChangeNotifierProvider.value(
      value: localeManager,
      child: App(i18n: i18n),
    ),
  );
```

and an application running as a locale consumer including some localizationDelegates:

```Dart
 ...
 child: Consumer<LocaleManager>(
        builder: (BuildContext context, LocaleManager localeManager, Widget? child) {
          return CupertinoApp(
            ...

            // localization

            localizationsDelegates: [I18nDelegate(i18n: i18n), GlobalCupertinoLocalizations.delegate],
            supportedLocales: localeManager.supportedLocales,
            locale: localeManager.locale
          );
        }
        )
```

## Commands

TODO
