```glsl
"#extension GL_OES_EGL_image_external : require\n" +

"precision mediump float;\n" +

"uniform float uDisplayP3ToSrgb;\n" +
"uniform samplerExternalOES sTexture;\n" +
"varying vec2 vTexCoord; \n" +

"const mat3 CCM_XYZ_TO_SRGB = mat3(\n" +
"     3.240969941904521, -0.9692436362808798,  0.05563007969699361,\n" +
"    -1.537383177570093,  1.87596750150772,   -0.2039769588889765,\n" +
"    -0.4986107602930033, 0.04155505740717561, 1.056971514242878\n" +
");\n" +

"const mat3 CCM_DISPLAY_P3_TO_XYZ = mat3(\n" +
"    0.4865709486482162, 0.2289745640697488, 0.0,\n" +
"    0.2656676931690929, 0.6917385218365062, 0.04511338185890257,\n" +
"    0.1982172852343625, 0.079286914093745,  1.04394436890097500\n" +
");\n" +


"float oetf_inverse_SMPTE_170M(float rgb) {\n" +
"    return rgb < 0.081 ? rgb / 4.5 : pow((rgb + 0.099) / 1.099, 1.0 / 0.45);\n" +
"}\n" +

"float oetf_SMPTE_170M(float linear) {\n" +
"    return linear < 0.018 ? 4.5 * linear : 1.099 * pow(linear, 0.45) - 0.099;\n" +
"}\n" +

"float oetf_inverse_sRGB(float rgb) {\n" +
"    return rgb <= 0.04045 ? rgb / 12.92 : pow((rgb + 0.055) / 1.055, 2.4);\n" +
"}\n" +

"float oetf_sRGB(float linear) {\n" +
"    return linear <= 0.0031308 ? 12.92 * linear : 1.055 * pow(linear, 1.0 / 2.4) - 0.055;\n" +
"}\n" +

"void main() {\n" +
"    vec4 color = texture2D(sTexture, vTexCoord);\n" +
"    if (uDisplayP3ToSrgb > 0.5) {\n" +
"        color.r = oetf_inverse_sRGB(color.r);\n" +
"        color.g = oetf_inverse_sRGB(color.g);\n" +
"        color.b = oetf_inverse_sRGB(color.b);\n" +
"        vec3 xyz = CCM_DISPLAY_P3_TO_XYZ * color.rgb;\n" +
"        vec3 rgb = CCM_XYZ_TO_SRGB * xyz;\n" +
"        color.r = oetf_SMPTE_170M(rgb.r);\n" +
"        color.g = oetf_SMPTE_170M(rgb.g);\n" +
"        color.b = oetf_SMPTE_170M(rgb.b);\n" +
"    }\n" +
"    gl_FragColor = color; \n" +
"}";

```