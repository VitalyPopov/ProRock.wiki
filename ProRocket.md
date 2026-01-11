ProRocket is the code generator that produces Delphi models used by ProRock.

Its main purpose is to remove manual work when dealing with structured schemas.

## What ProRocket does

ProRocket:
- reads schemas (starting with XSD),
- analyzes types, elements, and attributes,
- generates Delphi units containing MetaModels (types and classes).

The generated code is designed to work directly with ProRock Xmlite.

## Typical workflow

1. Take a schema (for example, XSD files from an API or document format).
2. Run ProRocket to generate Delphi units.
3. Use the generated units in your project.
4. Parse and serialize documents using Xmlite.

The result is a strongly-typed object model that mirrors the schema structure.

## Scope and evolution

At the moment, ProRocket focuses on:
- XML Schema–based workflows,
- generating reliable, readable Delphi code.

Support for additional formats and tooling is planned and will be added incrementally.

For hands-on examples, see [[Samples]].
