The Mineways' Cycles script has the ability to set up water shaders.

You can change which water shader you use by editing "WATER_SHADER_TYPE = (#)" (Line #68).
It looks like this by default:

    # WATER_SHADER_TYPE controls the water shader that will be used.
    # Use 0 for a solid block shader.
    # Use 1 for a semi-transparent flat shader.
    # Use 2 for a small, sharp waves shader.
    # Use 3 for a wavy shader.
    WATER_SHADER_TYPE = 1


Currently there are 4 inbuilt water shaders available.

Shader 0, the solid shader:
![](http://i.imgur.com/fDQjzz2.png)
This shader uses the default solid shader used by most blocks in Minecraft. It is not recommended to used this shader.

Shader 1, the transparent shader:
![](http://i.imgur.com/wumsWV7.png)
This shader is flat transparent shader, recommended for a "Minecraft" feel.

Shader 2, the choppy shader:
![](http://i.imgur.com/xHLnxuQ.png)
This shader uses a small amount of displacement to the water. Note that this displacement is static, so not recommended for use in animations.

Shader 3, the wave shader:
![](http://i.imgur.com/XV81lp2.png)
This shader uses more "real" techniques than the other shaders. It uses volume absorption to make the water blue, not the surface texture. It also uses static displacement on the surface.

All images can be found on [Imgur](http://imgur.com/a/Cy4Gk)