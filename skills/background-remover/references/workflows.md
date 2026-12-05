# Background Remover Workflows

## E-Commerce Product Cutouts
- Use `subject_focus: "product"`, `edge_refinement: "product_crisp"`, and either `backdrop: "transparent"` (`output_format: "png"`) or `backdrop: "studio_preset"` with `studio_preset: "ecommerce_white"`.

## Portraits, Headshots & Pets
- Use `subject_focus: "person"` or `"pet"` with `edge_refinement: "hair_fur"` to preserve fine strands and whiskers.
- For ID photos or profile cards, choose `backdrop: "custom_hex"` with an exact `#RRGGBB` value.
