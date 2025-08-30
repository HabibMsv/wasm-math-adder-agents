# Math Adder Agent (WebAssembly)

This project is a simple WebAssembly module that adds two integers.

## Input Schema
See [`schemas/input.json`](schemas/input.json)

## Output Schema
See [`schemas/output.json`](schemas/output.json)

## Usage
Example JavaScript to call the WASM:

```html
<script>
async function test() {
  const resp = await fetch('agent_add.wasm');
  const { instance } = await WebAssembly.instantiateStreaming(resp);
  console.log('2 + 3 =', instance.exports.add(2, 3));
}
test();
</script>
