# Release Notes

## v0.1.7

Version v0.1.7 renders the same image as v0.1.6 **using all**
available **CPUs**.

## v0.1.6

Scene with a **glass** material on the first sphere and a **mirror**
material on the second sphere. The ground triangles use a texture on a
**matte** material. Rendered via the Rust version of [PBRT][pbrt]:

![Improved picture rendered via Rust version of PBRT](https://www.janwalter.org/assets/spheres-differentials-texfilt_v0_1_6.png)

## v0.1.5

Scene with a **glass** material on the first sphere and a **mirror**
material on the second sphere. The ground triangles use a procedural
**checker** texture on a **matte** material. Rendered via the Rust
version of [PBRT][pbrt]:

![Improved picture rendered via Rust version of PBRT](https://www.janwalter.org/assets/spheres-differentials-texfilt_v0_1_5.png)

## v0.1.4

Scene with a glass material on the first sphere and a mirror material
on the second sphere, rendered via Rust version of [PBRT][pbrt]:

![Improved picture rendered via Rust version of PBRT](https://www.janwalter.org/assets/spheres-differentials-texfilt_v0_1_4.png)

The scene should render correctly now (using **matte**, **mirror**,
and **glass** materials).

- New **structs**: `SpecularTransmission` (implementing `Bxdf` trait),
  `TrowbridgeReitzDistribution`
- New **functions**: `nrm_faceforward_vec3()`, `refract()`,
  `fr_dielectric()`, `GlassMaterial::bsdf()`,
  `DirectLightingIntegrator::specular_transmit()`
- New **operators**: `RGBSpectrum::operator-`
- New **parameters**: `GlassMaterial::remap_roughness`
- Changed signature of trait function `Fresnel::evaluate()`
- `impl Fresnel for FresnelDielectric`
- New `fresnel` parameter in constructor of `SpecularReflection`
- `#[derive(PartialEq)]` for `TransportMode`

## v0.1.3

Scene with a mirror material on the second sphere, rendered via Rust
version of [PBRT][pbrt]:

![Improved picture rendered via Rust version of PBRT](https://www.janwalter.org/assets/spheres-differentials-texfilt_v0_1_3.png)

The scene should render correctly now (using **matte** and **mirror**
materials).

- Implemented `MirrorMaterial::compute_scattering_functions()`
- `MirrorMaterial::bsdf()`
- New `struct SpecularReflection` (implementing `f()`, `sample_f()`, and
  `get_type()` for `Bxdf` trait)
- New `trait Fresnel` with `Fresnel::evaluate()`
- New struct `FresnelNoOp` implementing `Fresnel::evaluate()`
- `Bxdf::sample_f()`
- `LambertianReflection::sample_f()` and `OrenNayar::sample_f()`
- `Bsdf::components()`, `Bsdf::local_to_world()`, and `Bsdf::sample_f()`
- `SurfaceInteraction::spawn_ray()`
- New functions `cosine_sample_hemisphere()` and `concentric_sample_disk()`
- `operator+` and `operator*` on `Normal3<T>`
- `operator[]` on `Point2<T>`
- New constants: `PI_OVER_2` and `PI_OVER_4`
- New utility function `cos_theta()`

## v0.1.2

Correct picture for matte material rendered via Rust version of [PBRT][pbrt]:

![Improved picture rendered via Rust version of PBRT](https://www.janwalter.org/assets/spheres-differentials-texfilt_v0_1_2.png)

The scene should render correctly now (using only **matte** materials).

- Sphere::phi_max in radians
- implemented Transform::transform_surface_interaction()
- implemented Transform::transform_normal()
- implemented Transform::transform_point_with_abs_error()
- changed 'struct Shading' to use some normals instead of vectors
- added vec3_abs_dot_nrm()
- renamed vec3_cross() to vec3_cross_vec3()
- impl<T> Neg for Normal3<T>
- impl Div<Float> for Normal3<f32>
- added nrm_cross_vec3()
- added nrm_normalize()
- added nrm_dot_nrm()
- added nrm_faceforward_nrm()

## v0.1.1

Improved picture rendered via Rust version of [PBRT][pbrt]:

![Improved picture rendered via Rust version of PBRT](https://www.janwalter.org/assets/spheres-differentials-texfilt_v0_1_1.png)

Basically the black spots on the ground of the test scene are gone
now.

- fixed bug in DistantLight::sample_li()
- switched to f32 for Float
- fixed get_1d()
- calculate ray.time via lerp()
- fixed some precision issues
- corrected absolute error for transformed point
- use double precision in vec3_cross()
- implement division by multiplying with inverse
- normalizing vectors

## v0.1.0

First picture rendered via Rust version of [PBRT][pbrt]:

![First picture rendered via Rust version of PBRT](https://www.janwalter.org/assets/spheres-differentials-texfilt_v0_1_0.png)

The original scene, rendered by the C++ version of **PBRT**, can be seen [here][org_pic].

Version 0.1.0 keeps the library in a single file with **7173** lines of code:

```
> wc lib.rs 
  7173  31925 268293 lib.rs
```

The first **613** lines are mainly used to create parts of
the [documentation][docs] and **example code** mentioned there. More
examples are kept in a subdirectory (called **examples**) and the one
file used to render the image above is called
**pbrt_spheres_differentials_texfilt.rs**. Version 0.1.0 consists of
**51** public **structs**, **5 enums**, **5 traits**, and **61**
public functions:

```
> grep "^pub struct" lib.rs | wc
     51     204    1302
> grep "^pub enum" lib.rs | wc
      5      20     115
> grep "^pub trait" lib.rs | wc
      5      20     108
> grep "^pub fn" lib.rs | wc
     61     500    3549
```

[pbrt]:http://www.pbrt.org/
[org_pic]: https://www.janwalter.org/assets/spheres-differentials-texfilt.png
[docs]: https://www.janwalter.org/doc/rust/pbrt/index.html
