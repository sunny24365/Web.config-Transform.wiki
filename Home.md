# Web.config Transform

This is an add-on to Visual Studio that lets you transform all projects with web.config in Solution based on environment chosen in Configuration Manager.

## Resources

* Installation - Download add-on from [Microsoft gallery](https://marketplace.visualstudio.com/items?itemName=sunny24365.WebconfigTransform)

## How to use

1. Open project solution in Visual Studio.
2. Select desired environment to be transformed in Configuration Manager.
3. Go to Tools and click Web.config Transform (Keyboard shortcut - Ctrl + W, Ctrl + T)

   ![Test](https://github.com/sunny24365/Web.config-Transform/blob/master/images/main.jpg)

4. Transformation results will be displayed in Output Window.

### Transformation Options

Go to Tools -> Options -> Web.config Transform -> Transformation Options to control areas to be transformed

   ![Test](https://github.com/sunny24365/Web.config-Transform/blob/master/images/options.jpg)

Transformation can be controlled for three regions: 
1. Appsettings - True/False
2. Connection strings - True/False
3. Endpoints - True/False
   Excluded Endpoints - comma separated names to be excluded. Two ways to add exclusions, Seperated by comma(,):
   1. Names - Name of endpoint - Exact match
   2. Addresses - part of URL - Contains match

   ![Test](https://github.com/sunny24365/Web.config-Transform/blob/master/images/settings.jpg)
  



