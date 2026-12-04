# jitkernel

[![Build](https://github.com/icosahedroninstrumentality/jitkernel/actions/workflows/build.yml/badge.svg)](https://github.com/icosahedroninstrumentality/jitkernel/actions/workflows/build.yml)

JITKernel is a cross-platform dynamic shader platform written in D. It supports shader generation, JIT compilation, dynamic texture allocations, automatic texture de-allocations, and functions-as-shaders.

The package is up on DUB! → [jitkernel.dub.pm](https://jitkernel.dub.pm/)

### Installation

Prerequisites:
- OpenGL development libraries for version 3.3 Core or higher.
- DUB package manager

Add the package to your D project with:
- `dub add jitkernel`

### Usage

```d
import jitkernel;

struct MyShaderData {
	Vector2 mouse;
	Radian time;
}

void main () {
	// ... set up your window with your method of choice

	// set up your shader kernel
	// your shader is defined by a real function, you can use D features inside of them
	auto kernel = new Kernel!MyShaderData((
		Kernel!MyShaderData k,
		Vector4 area,
		MyShaderData data,
	) {
		// link real data from the CPU to the GPU, it will update automatically
		auto mouse = k.link(data.mouse);
		auto time = k.link(data.time);

		auto mixed = k.uv.component!"xy" + mouse;
		// Kernel has methods for many GLSL functions
		auto blue = k.sin(time);

		// output a final color
		k.output(k.compose(
			mixed.component!"x",
			mixed.component!"y",
			blue,
			Radian(1),
		));
	});

	while (!windowShouldClose()) {
		// update buffers
		Texture.screen.clear();

		// Draw the shader with new inputs
		kernel.draw(
			Texture.screen,
			Texture.screen.rect,
			MyShaderData(/* ... */),
		);

		// Blit result to the window
		Texture.screen.copyTo(
			Texture.raw,
			Texture.screen.rect,
			Texture.screen.rect,
		);
	}
}
```

### Contact

- [Telegram](https://t.me/icosahedroninstrumentality)
- [Email](mailto:icosahedroninstrumentality@proton.me)!

Consider donating to support the development of JITKernel! [![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/icosahedroninstrumentality)
