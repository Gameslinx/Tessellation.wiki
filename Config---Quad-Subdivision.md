# Quad Subdivision
In KSP, the terrain does not have enough vertices for tessellation to look good. We need a vertex density high enough before we tessellate it using the shader. In a shader, a triangle can only be tessellated up to 64 times. To achieve this level of detail, the terrain needs subdividing. 

## Example
Here is an example taken from the Parallax Stock Textures pack which subdivides Kerbin's terrain.
```
@Kopernicus:FOR[ParallaxStock]
{
	@Body[Kerbin]
	{
		%PQS
		{
			%Mods
			{
				Subdivide
				{
					subdivisionLevel = 2              //Range 1 to 5
					advancedSubdivisionLevel = 32     //Range 1 to 64
					order = 999999                    //Constant
					//overrideDistLimit = true        //Allow range override
					//customDistLimit = 1100          //Range at which quads are subdivided     
				}
			}
		}
	}
}
```
This acts on individual terrain quads in an area around the craft. Only nearby quads are subdivided. **The maximum subdivision level is 5**. If you still don't have the level of detail that you require, you can 