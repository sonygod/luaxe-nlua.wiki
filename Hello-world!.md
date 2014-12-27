  `package ;`

  `import luaxe.Lua;`

  `import unityengine.*;`


  `class Main `

 `{`
    
    `public function new() {`

    `untyped __call__(SetMain, this);`
    `}`
    `@:keep    function Awake() {`

        `trace("Hello world" );`
    `}`


   `public static function main()`

    `{`

    `mMain = new Main();`

    `}`

  `}`