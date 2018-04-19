`SharpMap.Session.Instance.CoordinateSystemServices` does not expose the **WebMercator** coordinate system commonly used by tile services. This is an issue when attempting to overlay data from another coordinate system (eg WGS84 SRID 4326) on a tile layer. You will be aware that a transformation is required, but creating a transformation using `css.CreateTransformation(4326, 3857)` will result in significant mismatches on the Y-axis due to [well documented notes](https://alastaira.wordpress.com/2011/01/23/the-google-maps-bing-maps-spherical-mercator-projection/) on **3857** projecting on the ellipsoid rather than the sphere.

`ProjNet.CoordinateSystems.ProjectedCoordinateSystem.WebMercator` returns a projected coordinate system using the Web Mercator _spherical_ definition. For all intents and purposes, it appears to be the same as 3857 but there is some magic in the ProjNet code to make it a sphere (if you want to get into the nitty-gritty refer to ProjNet `Projection.ClassName` and `ProjectionsRegistry` ). And creating the transformation from the **WGS84** and **WebMercator** _coordinate systems_ using `css.CreateTransformation(ICoordinateSystem source, ICoordinateSystem target)` will result in data being correctly transformed and over-laid on Tile layer.

This is also an issue if you are dynamically transforming layers to or from 3857 by setting `Layer.TargetSRID` to define the transformation.

A session-based solution is to replace the 3857 definition at startup: 
```C#
using SharpMap.CoordinateSystems;
using ProjNet.CoordinateSystems.Transformations;
using SharpMap.Converters.WellKnownText;

public static class SharpMapUtility 
{
    /// <summary>
    /// Method to configure the SharpMap session.
    /// </summary>
    public static void Configure () 
    {

        // Create and populate coordinate system services object
        CoordinateSystemServices css = new CoordinateSystemServices(
           new CoordinateSystemFactory(Text.Encoding.UTF8), 
           new CoordinateTransformationFactory(),
           SpatialReference.GetAllReferenceSystems());

        // Now replace the EPSG definition with the WebMercator definition:
        ProjectedCoordinateSystem pcs = ProjectedCoordinateSystem.WebMercator;
        css.AddCoordinateSystem(pcs.AuthorityCode, pcs);

        // And complete initializing the SharpMap Session Instance:
        var gss = new NetTopologySuite.NtsGeometryServices();
        SharpMap.Session.Instance.SetGeometryServices(gss)
            .SetCoordinateSystemServices(css);
            .SetCoordinateSystemRepository(css);
    }
}
```
Now, data will be correctly transformed whenever using 3857 in `css.CreateTransformation(int sourceSrid, int targetSrid)` or `Layer.TargetSRID`.

