<script lang="ts">
  import type { SVGAttributes } from 'svelte/elements'

  type Props = SVGAttributes<SVGSVGElement>

  let { ...rest }: Props = $props()
</script>

<svg
  xmlns="http://www.w3.org/2000/svg"
  width="1em"
  height="1em"
  viewBox="0 0 256 256"
  fill="currentColor"
  {...rest}
>
  <path
    fill-rule="evenodd"
    d="M72,48H184a24,24,0,0,1,24,24V184a24,24,0,0,1-24,24H72a24,24,0,0,1-24-24V72A24,24,0,0,1,72,48Zm32,56a8,8,0,0,0-8,8v32a8,8,0,0,0,8,8h48a8,8,0,0,0,8-8V112a8,8,0,0,0-8-8Z"
  />
  <path
    d="M96,16a8,8,0,0,1,8,8V40H88V24A8,8,0,0,1,96,16Zm64,0a8,8,0,0,1,8,8V40H152V24A8,8,0,0,1,160,16ZM96,240a8,8,0,0,1-8-8V216h16v16A8,8,0,0,1,96,240Zm64,0a8,8,0,0,1-8-8V216h16v16A8,8,0,0,1,160,240ZM16,96a8,8,0,0,1,8-8H40v16H24A8,8,0,0,1,16,96Zm0,64a8,8,0,0,1,8-8H40v16H24A8,8,0,0,1,16,160ZM240,96a8,8,0,0,1-8,8H216V88h16A8,8,0,0,1,240,96Zm0,64a8,8,0,0,1-8,8H216V152h16A8,8,0,0,1,240,160Z"
  />
</svg>
