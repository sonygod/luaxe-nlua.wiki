	var a =	 Luanet.ctype(Transform);
	
	
	current.getTypedComponent(Transform).localPosition= new Vector3(10, 10, 0);

    var list =	current.getComponentsInChildrenOfType(Transform);
	
	  untyped  oo = untyped(list.GetEnumerator());


    while (untyped(oo.MoveNext())) {

      trace(untyped(oo.Current.name));

    }