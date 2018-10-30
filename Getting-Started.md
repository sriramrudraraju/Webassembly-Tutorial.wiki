# Getting Started With Webassembly and Asm.js Using Emscripten

> Note: Im working on mac, so all my commands will be for mac os

> Terminology: `emsdk` folder in which emscripten is installed. `webassembly-tutorial` folder in which compiled examples are served with static server.

## Installation

Install Emscripten and necessary dependencies using [Instructions](http://kripken.github.io/emscripten-site/docs/getting_started/downloads.html).

Dependencies

- Xcode & Xcode Command Line Tools
- Git
- Node.js (v8.12)
- Java(v8 JRE, v11 JDK)
- Python (v2.7.10 & v3.7). Updating [guide](http://osxdaily.com/2018/06/13/how-install-update-python-3x-mac/).
- emscripten-1.38.13

## Getting Started

More on getting started can be found [here](http://kripken.github.io/emscripten-site/docs/getting_started/Tutorial.html).

Compiling Instructions

- Open the `Terminal`.
- I created 2 folders at `emsdk/` for input and output files with names `emsdk/tests` for .c files and `emsdk/modules` for output .wasm or asm.js files.
- Go to `emsdk/emscripten/1.38.13`. (**COMPILING NEEDS TO BE RUN IN THIS PATH**)
- `./emcc -v` to check if emscripten is ready with its dependencies.
- Example: `./emcc ../../tests/hello_world.c -o ../../modules/hello.html -g`
  - emscripten compiles file from `../../tests/hello_world.c`
  - `-o` output
  - output to `../../modules/hello.html`
  - `-g` debug mode which generate `.wast` file

Running Examples

- Create a folder to run the examples. (I call it webassembly-tutorial)
- Install [serve](https://www.npmjs.com/package/serve) as static server or any modules similar to serve.

## Examples

### Example 1: Simple example to create .wasm file

Create file 1.c and paste

```
// File 1.c
#include <stdio.h>

int main(int argc, char **argv)
{
    printf("Hello World\n");
}
```

Compiling

- Run `./emcc ../../tests/1.c -s WASM=1 -o ../../modules/1.html`.

  - `-s WASM=1` gives .wasm file.

Emscripten generates 3 files 1.html, 1.js, 1.wasm

- .html : basic html file to which loads .js file (it has too much code to display the console log, but overall its a simple html which loads .js file)
- .js: has code to load the corresponding .wasm file (ways to load it) and other glue code, memory stuff.
- .wasm: will have the compiled byte code.

Running the example

1. Copy the generated files into `webassembly-tutorial` folder.
2. opening 1.html by clicking it will throw `Fetch API cannot load file:///xxx/xxx/projects/webassembly-tutorial/1.wasm. URL scheme must be "http" or "https" for CORS request.`
3. Cause internal to .js file, .wasm files are loaded using `fetch`. Thats the only way to get .wasm files as of now. Browsers doesn’t allow fetching of files without a server serving the files. So we need a sever, which is implemented using [serve](https://www.npmjs.com/package/serve).
4. Run command `serve` in `webassmebly-tutorial/` and opnen `localhost:5000` (default port for serve). and click `1.html` to see the console log.

### Example 2: Using custom defined function from .c (with .wasm file)

Follow these [instructions](https://developer.mozilla.org/en-US/docs/WebAssembly/C_to_wasm#Calling_a_custom_function_defined_in_C) for creating 2.c

```
// File 2.c
#include <stdio.h>
#include <emscripten/emscripten.h>

int main(int argc, char ** argv) {
    printf("Hello World\n");
}

#ifdef __cplusplus
extern "C" {
#endif

// Note: EMSCRIPTEN_KEEPALIVE is used, so no need to use EXPORTED_FUNCTIONS while compiling
void EMSCRIPTEN_KEEPALIVE myFunction(int argc, char ** argv) {
  printf("MyFunction Called\n");
}

#ifdef __cplusplus
}
#endif
```

Compiling

- Run `./emcc -o ../../modules/2.html ../../tests/2.c -O3 -s WASM=1 -s NO_EXIT_RUNTIME=1 -s EXTRA_EXPORTED_RUNTIME_METHODS='["ccall"]'`
- Geneartes 3 files 2.html, 2.js, 2.wasm

Running the example

- Copy the files to `webassembly-tutorial`, in which `serve` is already running.
- Open 2.html, can only console log.
- Update the .html code as mentioned in the [instructions](https://developer.mozilla.org/en-US/docs/WebAssembly/C_to_wasm#Calling_a_custom_function_defined_in_C).
- Click the newly added button to see alert and new console.

### Example 3: Using custom defined function from .c (with asm.js files)

Will use the same code in above .c file as above. But will compile to asm.js format

```
// File 3.c
#include <stdio.h>
#include <emscripten/emscripten.h>

int main(int argc, char **argv)
{
    printf("Hello World\n");
}

#ifdef __cplusplus
extern "C"
{
#endif

    void EMSCRIPTEN_KEEPALIVE myFunction(int argc, char **argv)
    {
        printf("MyFunction Called\n");
    }

#ifdef __cplusplus
}
#endif
```

Compiling

- Run `./emcc -o ../../modules/3.html ../../tests/3.c -O3 -s WASM=0 -s NO_EXIT_RUNTIME=1 -s EXTRA_EXPORTED_RUNTIME_METHODS='["ccall"]'`
- `WASM=0` generates asm.js files
- .mem file will be created for memory management.

Running

- Copy the genrated 3 files to `webassembly-tutorial`
- Open 3.html. Can see console.log
- update 3.html as shown in above example to add button
- Click the newly added button to see function executing.

> Note: If encountered with some error relating to loading files, use [this](https://stackoverflow.com/questions/46332158/assertion-failed-you-need-to-wait-for-the-runtime-to-be-ready-error-when-call) syntax. Will be using this syntax in future examples.

### Example 4: Working with standalone .wasm files.

- The above generated .wasm files doesn’t simple work until some glue code is available. So need to compile it in a different way.
- And also few commands like `printf` will not be compiled to standalone mode. [Issue](https://github.com/kripken/emscripten/issues/5912).
- For now use only computational functions which return something for standalone modules.
- But the SIDE_MODULE=1 shown in [guide](https://github.com/kripken/emscripten/wiki/WebAssembly-Standalone) doesn’t work. Don’t know why.

Create a file called addition.c

```
// File addition.c
#include <stdio.h>

float addition(float a, float b)
{
    return a + b;
}
```

Compiling 1

- Run `./emcc ../../tests/addition.c -s ONLY_MY_CODE=1 -s WASM=1 -o ../../modules/additionWasm.js`
- Will generate 2 files, additionWasm.js, additionWasm.wasm

Running 1

- Copy additionWasm.wasm to `webassembly-tutorial`. ignore .js file.
- Create a additionWasm.html file

```html
<!doctype html>

<html>

<head>
    <meta charset="utf-8">
    <title>Addition Wasm</title>
</head>

<body>
    <script>
        const memory = new WebAssembly.Memory({ initial: 256, maximum: 256 });
        const importObj = {
            env: {
                abortStackOverflow: () => {
                    throw new Error("overflow");
                },
                table: new WebAssembly.Table({
                    initial: 0,
                    maximum: 0,
                    element: "anyfunc"
                }),
                tableBase: 0,
                memory: memory,
                memoryBase: 1024,
                STACKTOP: 0,
                STACK_MAX: memory.buffer.byteLength
            }
        };

        fetch('additionWasm.wasm').then(response =>
            response.arrayBuffer()
        ).then(bytes =>
            WebAssembly.instantiate(bytes, importObj)
        ).then(result => {
            const exports = result.instance.exports;
            console.log(exports);
        });
    </script>
</body>

</html>
```

- We need to define the importObj manually as it is required param for instantiate. As we using standalone mode we need to define importObj.
  Mentioned in [issue](https://github.com/WebAssembly/binaryen/issues/670#issuecomment-344546116).
- And open additionWasm.html page and look into dev tools console.tab
- Empty object will be printed to console. Since the functions are not exposed in c code. The compiler doesn’t know whether to to expose them or not.
- So webassembly’s instance.exports will be empty object.

Expose the functions using **EXPORTED_FUNCTIONS** or **EMSCRIPTEN_KEEPALIVE**

Compiling 2

- Run `./emcc ../../tests/addition.c -s ONLY_MY_CODE=1 -s WASM=1 -s EXPORTED_FUNCTIONS="['_addition']" -o ../../modules/additionWasm.js`

Running 2

- Copy the new additionWasm.wasm to `webassembly-tutorial` and open additionWasm.html.
- \_additon function in exports object.
- add `console.log(exports._addition(1,2))` to use the \_addition function. Lookup additionWasm.html for full code.

### Example 5: Working with asm.js files

No standalone for asm.js format

Compile

- Run `./emcc -o ../../modules/additionAsm.html ../../tests/addition.c -O3 -s WASM=0 -s NO_EXIT_RUNTIME=1 -s EXPORTED_FUNCTIONS="['_addition']" -s EXTRA_EXPORTED_RUNTIME_METHODS='["cwrap"]' -s ASSERTIONS=1`

Running

- Copy additionAsm.js, additionAsm.html.mem to `webassembly-tutorial`. Ignore additionAsm.html, as we create owr own.
- Create a additionAsm.html

```html
<!doctype html>

<html>

<head>
  <meta charset="utf-8">
  <title>WASM test</title>
</head>

<body>
  <script type="text/javascript" src="additionAsm.js"></script>
  <script>
    Module['onRuntimeInitialized'] = onRuntimeInitialized;
    Module.cwrap('_addition ', 'number');

    function onRuntimeInitialized() {
      console.log('Addition of 3, 2 is', _addition(3, 2));
    }

  </script>
</body>

</html>
```

- Open additionAsm.html and see the console tab for the output.
- More ways of executing asm.js logic after file loaded can be found [here](http://kripken.github.io/emscripten-site/docs/getting_started/FAQ.html#how-can-i-tell-when-the-page-is-fully-loaded-and-it-is-safe-to-call-compiled-functions).

### Example 6: Combining WASM and ASM

- Lets use the same _additionWasm.wasm_ generated from example 4.
- We can use the above generated _additionAsm.js_. But it uses callback syntax.
- Will generate new _addition.Asm.js_ which will have promise kind of syntax.

Compiling

- Run `./emcc -o ../../modules/additionAsm2.html ../../tests/addition.c -O3 -s WASM=0 -s NO_EXIT_RUNTIME=1 -s EXPORTED_FUNCTIONS="['_addition']" -s EXTRA_EXPORTED_RUNTIME_METHODS='["cwrap"]' -s MODULARIZE=1 -s 'EXPORT_NAME="MyCode"' -s ASSERTIONS=1`
- We can generate asm files with **-s MODULARIZE=1 -s 'EXPORT_NAME="MyCode"'** syntax, so that importing functions can be done using promise like syntax.
  Create Combined.html

Running

- Copy new generated additionAsm2.js and additionAsm2.html.mem to `webassembly-tutorial`.
- Create Combined.html

```html
<!doctype html>

<html>

<head>
    <meta charset="utf-8">
    <title>WASM test</title>
</head>

<body>
    <script>
        // To check if webassembly is supported by browser, follow below link
        // https://stackoverflow.com/questions/47879864/how-can-i-check-if-a-browser-supports-webassembly
        const supported = (() => {
            try {
                if (typeof WebAssembly === "object"
                    && typeof WebAssembly.instantiate === "function") {
                    const module = new WebAssembly.Module(Uint8Array.of(0x0, 0x61, 0x73, 0x6d, 0x01, 0x00, 0x00, 0x00));
                    if (module instanceof WebAssembly.Module)
                        return new WebAssembly.Instance(module) instanceof WebAssembly.Instance;
                }
            } catch (e) {
            }
            return false;
        })();

        async function loadWasmFile(filename, importObject) {
            try {
                const response = await fetch(`${filename}Wasm.wasm`);
                const bytes = await response.arrayBuffer();
                const result = await WebAssembly.instantiate(bytes, importObject);
                const exports = result.instance.exports;
                executtor(exports, 'wasm');
            } catch (error) {
                throw new Error(error);
            }
        }

        async function loadAsmFile(filename) {
            // creates a script tag with filenameAsm.js to the DOM
            const scriptPromise = new Promise((resolve, reject) => {
                const script = document.createElement('script');
                document.body.appendChild(script);
                script.onload = resolve;
                script.onerror = reject;
                script.async = true;
                script.src = `${filename}Asm2.js`;
            });

            try {
                await scriptPromise;
                // for some reason, if i use await MyCode(), .html.mem file never downloads :(
                // MyCode is th name used when compiling the .c file
                MyCode().then((Module) => {
                    executtor(Module, 'Asm');
                });
            } catch (error) {
                throw new Error(error);
            }
        }

        async function runAssemblyModule(filename, importObject) {
            if (supported) {
                console.info("WebAssembly is supported");
                // Loading wasm has to be done here
                const result = await loadWasmFile(filename, importObject);

            } else {
                console.error("WebAssembly is not supported");
                // loading asm has to be done here
                const exports = await loadAsmFile(filename);
            }
        }

        // common call back for successful compilation
        function executtor(exports, tech) {
            console.log(`addition of 1, 2 using ${tech}`, exports._addition(1, 2));
        }

        (async function () {
            // wasm module needs importObj to be defined. look up below github comments
            // https://github.com/WebAssembly/binaryen/issues/670#issuecomment-344546116
            const memory = new WebAssembly.Memory({ initial: 256, maximum: 256 });
            const importObj = {
                env: {
                    abortStackOverflow: () => {
                        throw new Error("overflow");
                    },
                    table: new WebAssembly.Table({
                        initial: 0,
                        maximum: 0,
                        element: "anyfunc"
                    }),
                    tableBase: 0,
                    memory: memory,
                    memoryBase: 1024,
                    STACKTOP: 0,
                    STACK_MAX: memory.buffer.byteLength
                }
            };
            await runAssemblyModule('addition', importObj);
        })()
    </script>
</body>

</html>
```

- Open combined.html to see the output in console tab

