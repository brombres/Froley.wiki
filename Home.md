# Overview
Froley is a "compiler compiler" for creating virtual machine-based tokenizers and parsers.

A single `.froley` definition file is compiled to a `.json` file containing compressed bytecode as well as various definitions. Froley can save the JSON file for further processing with the `--json` option and/or it can create and/or update a complete parser and tokenizer framework in a specified language. Currently only Rogue is supported.

The `Demos/` folder contains several full Froley examples that can be adapted to your own projects. In each case only the `.froley` file is necessary and all other parser infrastructure can be generated from it.

Ensure that [Rogue](https://github.com/AbePralle/Rogue) is installed and then execute the following commands to try the different examples:

* `rogo simple`
* `rogo csq`
* `rogo json`
* `rogo asm`

See:
- [[.froley Files]]
- [[Froley Tokenizer Language]]
- [[Froley Parser Language]]

# Usage
    froley filename.froley [host-language] [options]

## Host Languages
Froley can generate outputs for the following target languages and formats:
* `--target=json`
* `--target=rogue`

Use `--<target-language>` to include output for that language. Any successive
options will apply only to that language until another `--target` is specified.

## General Options
<table>
  <tr><th width="25%">Option</th><th>Description</th></tr>
  <tr><td>--language=<em>name</em></td><td>Specifies the name of the language that the Froley-generated Tokenizer and Parser will parse. For example, to generate Rogue source code that will parse a language called Simple you would write <code>froley --language=Simple --target=rogue</code>. If no --language is specified then the base name of the <code>.froley</code> filename is used as the language name.</td></tr>
</table>

## Language-Specific Options
### `--target=json`
<table>
  <tr><th width="25%">Option</th><th>Description</th></tr>
  <tr><td>--output=<em>folder</em></td><td>Specifies the output folder for generated code.</td></tr>
</table>

### `--target=rogue`
<table>
  <tr><th width="25%">Option</th><th>Description</th></tr>
  <tr><td>
    --framework
  </td><td>
    Creates the following framework files for language "XYZ" if they do not exist: <code>XYZError.rogue</code>, <code>XYZParser.rogue</code>, <code>XYZToken.rogue</code>, <code>XYZTokenizer.rogue</code>. Updates <code>XYZCmd.rogue</code> with starter class definitions of any new command nodes that are not yet defined. Does not delete any code.
  </td></tr>
  <tr><td>
    --main
  </td><td>
    Creates a main file (if it does not yet exist) to test out the parser and tokenizer. Implies '--framework</code>.
  </td></tr>
  <tr><td>
    --output=<em>folder</em>
  </td><td>
    Specifies the output folder for generated code.
  </td></tr>
</table>
