
	 c# code
===
       
			env = new Lua();
	        env.LoadCLRPackage();
	
	        env["this"] = this; // Give the script access to the gameobject.
	        env["transform"] = transform;
	       	
	        var path = Application.streamingAssetsPath + "/lua/?.lua";
		
	        var ss = string.Format("package.path =';{0}'", path);
	
	        //Debug.Log(ss);
	        env.DoString(ss);