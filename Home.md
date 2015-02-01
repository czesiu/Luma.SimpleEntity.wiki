Welcome to the Luma.SimpleEntity wiki!

Notes:
If you loading assemblies in ReflectionOnly context then you shouldn't load mscorlib and System.Runtime because they are already loaded.

Example:
Code generation host exists in .NET 4 runtime. Client is PCL and when load mscorlib or System.Runtime from PCL and want to get exported types you can get exception like this:
Could not load type 'System.Object' from assembly 'System.Runtime, Version=4.0.0.0, Culture=neutral, PublicKeyToken=b03f5f7f11d50a3a' because the parent does not exist