# Catholic Short-Form Video Generator (n8n Workflow)

This repository contains an n8n workflow designed to generate cinematic, multi-scene Catholic short-form videos.

## Features
- **Multi-Scene Scripting**: Generates 3–6 distinct scenes with specific Catholic imagery prompts and on-screen text.
- **Dynamic Image Generation**: Uses DALL-E 3 to create reverent, high-quality Catholic visuals.
- **Automated Text Overlay**: Dynamically overlays scene text onto images using Cloudinary transformations.
- **Shotstack Assembly**: Automatically builds a 10-second video sequence with quick cuts and zoom effects.

## Workflow Structure
1. **Webhook**: Triggers the process with a topic.
2. **Script Generator (OpenAI)**: Produces a JSON script with multiple scenes.
3. **Split Scenes**: Breaks the array into individual items for processing.
4. **Generate Image (DALL-E 3)**: Creates a unique image for each scene.
5. **Cloudinary Upload**: Stores the image and provides a public URL.
6. **Apply Text Overlay**: Uses Cloudinary URL transformations to add text.
7. **Aggregate URLs**: Collects all processed image URLs.
8. **Shotstack Assembly**: Sends the final timeline to Shotstack for rendering.

## Setup Instructions
1. Import the `catholic_video_workflow.json` file into your n8n instance.
2. Configure the following credentials in n8n:
   - **OpenAI**: For script and image generation.
   - **Cloudinary**: For image hosting and text overlay.
   - **Shotstack**: For video rendering (API Key required in the HTTP Request node).
3. Ensure your Cloudinary account has a default font or update the transformation string in the "Apply Text Overlay" node.

## JSON Schema (Core Fix)
The workflow enforces the following output schema from the AI:
```json
{
  "script": "15–30 words",
  "scenes": [
    { "onScreenText": "3–6 words", "imagePrompt": "cinematic catholic prompt" }
  ]
}
```
