# Overview

The configuration file, default name is `querly.yml`, will look like the following.

```yml
rules:
  ...
preprocessor:
  ...
tagging:
  ...
```

# rules

`rules` is array of rule hash.

```yml
  - id: com.sideci.json
    pattern: Net::HTTP
    message: Should use `HTTPClient` instead of `Net::HTTP`
    justification:
      - No exception!
    before:
      - "Net::HTTP.get(url)"
    after:
      - HTTPClient.new.get_content(url)
```

The rule hash contains following keys:

* `id` Identifier of the rule, must be unique (string)
* `pattern` Patterns to find out (string, or array of string)
* `message` Error message to explain why the code fragment needs special care (string)
* `justification` When the *bad use* is allowed (string, or array of string)
* `before` Sample ruby code to find out (string, or array of string)
* `after` Sample ruby code to be fixed (string, or array of string)

# preprocessor

When your project contains `.slim`, `.haml`, or any templates which contains Ruby code, preprocessor is to translate the templates to Ruby code.
`preprocessor` is a hash; key of extension of the templates, value of command line.

```
.slim: slimrb --compile
```

The command will be executed with stdin of template code, and should emit ruby code to stdout.

> Unfortunately, there is no good option to do that with `haml` gem or erb...

# tagging

