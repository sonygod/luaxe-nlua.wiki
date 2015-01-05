testfile.hx
	
    var a =	 Luanet.ctype(Transform);
	
	
	current.getTypedComponent(Transform).localPosition= new Vector3(10, 10, 0);

    var list =	current.getComponentsInChildrenOfType(Transform);
	
	  untyped  oo = untyped(list.GetEnumerator());


    while (untyped(oo.MoveNext())) {

      trace(untyped(oo.Current.name));

    }


it's base on Luanet.ctype,see the source:


	 public static function getTypedComponent<T>(c:Component, type:Class<T>):T {
	          return cast c.GetComponent(untyped(Luanet.ctype(type)));
	  }
	
	  public static function getComponentsInChildrenOfType<T>(c:Component, type:Class<T>) {
	    return cast (c.GetComponentsInChildren(untyped(Luanet.ctype(type))));
	  }