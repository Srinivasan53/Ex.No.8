# Exp 8: Reproducing an Image Using Prompts for Image Generation

### Date: 08-12-2026
### Reg. No.: 212224220105

## Aim
To show how text-to-image tools can reproduce an existing image when the prompt describes it precisely. I pick the key elements of each image (subjects, colors, textures, lighting, background, composition and style) and use them to write prompts that generate an image as close as possible to the original.

## Tools Used
- DALL·E (OpenAI), for generating the images
- (Optional alternatives: Stable Diffusion, Midjourney)

I chose two images: **Image 1, a sunset over mountains with a river** (landscape) and **Image 2, a cup of coffee by a window on a rainy day** (indoor, close-up).

---

# IMAGE 1: Sunset over Mountains and a River

**Original image:** *(insert original image here)*

## 1. Analysis of the original image

| Element | What I observed |
|---|---|
| Subject | Mountain range, a winding river in the valley, a few pine trees on the shore |
| Colors | Orange and golden sky fading into pink and purple at the top; dark purple-blue mountains |
| Textures | Smooth, glassy water; soft, wispy clouds; rough, rocky mountain slopes |
| Lighting | Low sun near the horizon, warm backlight, long soft shadows, reflection of the sky on the water |
| Background | Distant layered mountains fading into haze |
| Composition | River leads the eye from the bottom centre up to the sun; mountains fill the middle; sky takes the top third |
| Style | Realistic landscape photography |

## 2. Prompts used

**Prompt 1 (basic)**
> A sunset over a mountain range with a river.

**Prompt 2 (added details)**
> A sunset over dark purple mountains with a golden-orange sky, and a calm river flowing through the valley reflecting the colors of the sky, with a few pine trees along the shore.

**Prompt 3 (style and influence added)**
> A realistic landscape photograph of a sunset over dark purple mountains, golden-orange sky fading to pink and purple, a calm river in the valley mirroring the sky, a few pine trees along the shore, soft wispy clouds, shot with a wide-angle lens, natural colors.

**Prompt 4 (final, fine-tuned)**
> A realistic wide-angle landscape photograph at sunset. A winding river starts at the bottom centre and leads towards the horizon, with a glassy surface that reflects a golden-orange sky. Layered dark purple mountains fade into haze in the distance. A few pine trees stand on the right shore. Soft pastel pink and purple wispy clouds in the upper sky. The sun sits low just above the mountains, giving warm backlight and long soft shadows. Calm, peaceful mood, high detail, 16:9.

## 3. Generated image
**Final generated image:** *(insert generated image for Prompt 4 here)*

## 4. Comparison report

| Aspect | Prompt 1 | Prompt 2 | Prompt 3 | Prompt 4 (final) |
|---|---|---|---|---|
| Subject match | Mountains and river present, but different layout | Close, trees added | Close | Very close |
| Colors | Generic orange sunset | Better, but purple tones too weak | Good | Very close to original |
| Lighting | Flat | Warm but no backlight | Better | Backlight and reflection visible |
| Composition | Random | Random | River not leading the eye | River leads towards the sun |
| Style | Looked like an illustration | Mixed | Photo-like | Realistic photograph |
| Overall closeness | Low | Medium | Good | High |

**Similarities:** subject, color palette, overall mood and the reflection on the water.
**Differences:** the tree shapes and exact cloud pattern could not be matched exactly, and the mountain outline was slightly different.

**Adjustments made:** I added colors (golden-orange, purple) in Prompt 2, the word "photograph" and lens type in Prompt 3, and the exact position of the river, trees and sun in Prompt 4.

---

# IMAGE 2: Coffee Cup by a Window on a Rainy Day

**Original image:** *(insert original image here)*

## 1. Analysis of the original image

| Element | What I observed |
|---|---|
| Subject | White ceramic cup of coffee with steam, on a wooden table; a book next to it |
| Colors | Warm browns and creamy white inside, cool grey-blue outside the window |
| Textures | Glossy ceramic, grainy wood, water droplets on the glass, soft steam |
| Lighting | Soft, dim daylight from the window, gentle highlights on the cup rim |
| Background | Blurred window with raindrops and a grey city or trees outside |
| Composition | Cup in the lower-left third, window and rain in the background, shallow depth of field |
| Style | Realistic, cozy lifestyle photography |

## 2. Prompts used

**Prompt 1 (basic)**
> A cup of coffee near a window on a rainy day.

**Prompt 2 (added details)**
> A white ceramic cup of hot coffee with steam on a wooden table next to a window with raindrops on the glass, and a book beside the cup.

**Prompt 3 (style added)**
> A cozy lifestyle photograph of a white ceramic cup of steaming coffee on a wooden table, a closed book beside it, rain droplets running down the window behind, soft grey daylight, shallow depth of field, warm tones.

**Prompt 4 (final, fine-tuned)**
> A close-up, cozy lifestyle photograph of a glossy white ceramic cup of hot coffee with soft rising steam, placed in the lower-left of the frame on a grainy wooden table. A closed hardcover book lies next to it. Behind, a blurred window covered in rain droplets with a dim grey outdoor scene. Soft, diffused daylight from the window creates gentle highlights on the cup rim. Warm brown tones inside the room against cool grey-blue tones outside. Shallow depth of field, 50mm lens, calm mood, 4:3.

## 3. Generated image
**Final generated image:** *(insert generated image for Prompt 4 here)*

## 4. Comparison report

| Aspect | Prompt 1 | Prompt 2 | Prompt 3 | Prompt 4 (final) |
|---|---|---|---|---|
| Subject match | Cup and window present, no book | Cup, book and rain present | Good | Very close |
| Colors | Dull | Warm, but outside too bright | Better | Warm inside and cool outside, as in the original |
| Lighting | Harsh | Okay | Soft | Soft with highlights on the rim |
| Composition | Cup centred | Cup centred | Cup centred | Cup in the lower-left third |
| Style | Plain stock photo look | Plain | Cozy | Cozy and realistic |
| Overall closeness | Low | Medium | Good | High |

**Similarities:** the cup, the steam, the rain on the window and the overall cozy feel.
**Differences:** the cup handle direction and the book's cover design were not the same, and the steam shape was different.

**Adjustments made:** I added the book and wooden table in Prompt 2, the lighting and depth of field in Prompt 3, and the exact position, lens and color contrast in Prompt 4.

---

## Observations on prompting
- A simple prompt gives the "idea" of the image but the layout, colors and lighting are all left to the model's guess.
- The biggest improvements came from three things: naming exact colors, describing the lighting, and saying where objects sit in the frame.
- Adding a style word like "realistic photograph" or "wide-angle lens" changed the look of the whole image more than I expected.
- Even the best prompt cannot copy small details exactly, like the shape of individual trees, clouds or the cover of the book.
- Each time I changed only one thing in the prompt, it was easier to see what that change did.

## Conclusion
By using detailed and well-crafted prompts, text-to-image models can reproduce an image quite closely. The quality of the generated image depends on how accurately the prompt describes the key elements of the original. This experiment showed that refining and repeating the prompt step by step gets much better results than a single attempt. With practice, such tools can generate images that match real-world visuals, which is useful for creative and practical work.

## Result
The prompts for both images were written and refined, and the corresponding images were generated successfully.
