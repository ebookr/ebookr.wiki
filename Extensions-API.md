ebookr handles extensions to markdown through HTML-inspired tags.

    // not HTML-like, but works
    <tag>
    // "value" will be available for parser in parameter "attr"
    <closed-tag attr="value" />
    // The text "Some text" is available for parser in "text"
    <open-tag attr1="value" attr2="value">Some text</open-tag>

These snippets are parsed and rendered in ebookr, two different functionalities that respectively reads metadata and converts them into output in a given format. Tags are usually added en masse from their respective modules. The following shows an example of utilizing the API in an extension:

    var util = require('util');
    
    module.exports = function (ebookr) {
      // <foo />
      ebookr.addParser('foo', function () {
        // do something
      });
      // <foo /> => test
      ebookr.addRenderer('foo', function () {
        return "test";
      });
      // <bar id="test">test</bar>
      ebookr.addParsers({
        'bar': function (id, text) {
          // do something with id and text
          // text is what is between the tags, e.g. <tag>THIS IS TEXT</tag>
          // remember to return whatever you want to use in renderer
          return [id, text];
        }
      });
      // <bar id="test">test</bar> => <h1 id="test">test</h1>
      ebookr.addRenderers({
        'bar': function (id, text) {
          // the parameters reflect the array returned from the parser
          return util.format('<h1 id="%s">%s</h1>', id, text);
        }
      });
    };