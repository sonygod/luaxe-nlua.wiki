	--calling int obj::OutMethod1(int,out int,out int)
	retVal,out1,out2=obj:OutMethod1(intVal)
	--calling void obj::OutMethod2(int,out int)
	retVal,out1=obj:OutMethod2(inVal) –retValsera nil
	--calling int obj:RefMethod(int,ref int)
	retVal,ref1=obj:RefMethod(inVal,ref)

current can only use untyped __ lua __("luacode");