To answer requests from clients the server employs a custom format to serialize objects that is derived from [XML](http://en.wikipedia.org/wiki/XML). As in XML, each object starts with "begin:", followed by the name of the object and are ended by "end:", followed by the name of the object. Objects have attributes, that are either simple or can be complex objects themselves.
For example:
<pre>
begin:foobar
  begin:intlist
     0
     1
     2
  end:intlist
  length: 3
end:foobar
</pre>

For a complete list of possible serialized objects, see [here](https://github.com/ogrady/inf3project/wiki/EBNF).
