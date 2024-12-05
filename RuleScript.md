### func `new`

> function **new**(?`interp`:*RuleScriptInterp*, ?`parser`:*Parser*)

```haxe
script = new RuleScript(new RuleScriptInterp(), new HxParser());
```
- `interp` - interpreter to be used in the script. The default `value` is an instance of the *RuleScriptInterp* class.

- `parser` - parser to be used, when calling the `execute`/`tryExecute` function with a string as the first argument. Parsers from [RuleParsers](https://github.com/Kriptel/RuleParsers) can also be used as an argument

### func `execute`
> function **execute**(`code`:*StringOrExpr*):*Dynamic*

- `code` - сan be a *string* or hscript.Expr.

### var `superInstance`

> var superInstance:*Dynamic*

> source
```haxe
script.superInstance = obj; // obj with `x(default,set):float` field.
```
> script
```haxe
x = 100; // The x field of obj will be changed to 100,
```