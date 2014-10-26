ebookr handles extensions to markdown through HTML-inspired tags.

    <tag> // not HTML-like, but works
    <closed-tag attr="value" />
    <open-tag attr1="value" attr2="value">Some text</open-tag> // Some text is not parsed

These snippets are parsed and rendered in ebookr, two different functionalities that respectively reads metadata and converts them into output in a given format. Tags are usually added en masse from their respective modules. The following shows examples of utilizing the API:

    var ebookr = require('ebookr'),
        util = require('util');
    // <foo />
    ebookr.addParser('foo', function () {
      // do something
    });
    // <bar id="test">test</bar>
    ebookr.addParsers({
      'bar': function (id) {
        // do something
      },
      '/bar': function () {
        // do something
      }
    });
    // <foo /> => test
    ebookr.addRenderer('foo', function () {
      return "test";
    });
    // <bar id="test">test</bar> => <h1 id="test">test</h1>
    ebookr.addParsers({
      'bar': function (id) {
        return util.format('<h1 id="%s">', id);
      },
      '/bar': function () {
        return '</h1>';
      }
    });