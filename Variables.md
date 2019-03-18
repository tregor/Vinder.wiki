# Variables

Variables in **Vinder** are made from simple construction like: `<!$var!>`, where $var is an element of $data Array (see more in Basics)

* Simple variables
As said above, to print any variable you just need to provide simple construction like: `<!$var!>`

* Arrays
Arrays in **Vinder** has same construction as in PHP. But here you can not get data with square brackets.
So, as example to get data from $array['data']['key'] you will need to provide code like: `<!$array.data.key!>`

You also can use any variable or digital index as array key. `<!$array.data.$key!>` will be similar with `$array['data'][$key]` in PHP. And `<!$array.data.0!>` will be similar with `$array['data'][0]` in PHP.

* Objects
Next variable type is Objects. And here you also have full control!
To get propertie 'bar' of an object, stored in $foo var, you will need to provide same code: `<!$foo->bar!>`

* Methods
Of course, if you have objects, so you can have methods for those objects, that return some values. For example to print method bar() return value of object, stored in $foo var, you'll need code like: `<!$foo->bar()!>`

* Predefined Variables
There will be some predefined variables soon, like Vinder version, current config and etc.

* More examples
You can do any you want to get access to your variables! There some examples on PHP and on Vinder:
`<!$data!>` = `$data`;
`<!$data.test!>` = `$data['test']`;
`<!$data.class->foo!>` = `$data['class']->foo`;
`<!$data.class->bar()!>` = `$data['class']->bar()`;
`<!$data.class->bar()->foo!>` = `$data['class']->bar()->foo`;
`<!$data.class->bar($test)!>` = `$data['class']->bar($test)`;
`<!$data.class->bar(3)!>` = `$data['class']->bar(3)`;
`<!$data.class->bar("foo")!>` = `$data['class']->bar("foo")`;
`<!$data.class->bar().foo!>` = `$data['class']->bar($test)['foo']`;