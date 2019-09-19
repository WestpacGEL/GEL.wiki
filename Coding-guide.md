* Use rems except for...
  * border-width
  * ~~border-radius~~
  * outline
  * outline-offset
  * @media queries (until we discuss)
* Boolean props follow the `isPropname` convention
* Configure propTypes for all props
  * Provide simple concise description (comment) for each propType declaration
  * Supplement with any further helpful usage details as appropriate
  * Don't mention default values within these comments, these are automatically rendered in a props table within dev docs
* Group style objects nested within a variable to keep styles tidy, as appropriate
* Props accept an array value to set values per breakpoint, as appropriate
* 'Tokenise' all styles providing 'characteristics of design'
* Provide a `tag` prop to set the component’s outer element if beneficial