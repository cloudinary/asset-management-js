# Family

Model family:
* `flux`: Photorealistic images (FLUX.2 Klein 9B / FLUX.2 Pro).
* `recraft`: Vector and illustration (Recraft V3 / Recraft V4).
* `gpt-image`: Campaign and marketing images (GPT Image 2.6 Flare /
  GPT Image 2.6 Sunburst).
* `nano-banana`: General purpose generation (Nano Banana 1 / Nano
  Banana 2).
* `ideogram`: Realism, text rendering, and artistic generation
  (Ideogram V4).
* `mai-image`: Microsoft's image model (MAI Image 2.7 Flash / MAI
  Image 2.7).


## Example Usage

```typescript
import { Family } from "@cloudinary/asset-management/models/components";

let value: Family = "flux";
```

## Values

```typescript
"flux" | "recraft" | "gpt-image" | "nano-banana" | "ideogram" | "mai-image"
```