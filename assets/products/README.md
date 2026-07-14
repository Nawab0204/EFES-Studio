# EFES Studio - Products Assets Directory

Place your custom product images and videos in this folder to represent them on the website.
The application is pre-configured to look for the following files in this folder:

1. `purple_olive_chairs.png` (or `input_file_0.png`) - Two chairs with craftsman
2. `pink_armchair_front.png` (or `input_file_1.png`) - Dusty pink armchair front view
3. `pink_armchair_side.png` (or `input_file_2.png`) - Dusty pink armchair side view
4. `red_sofa.png` (or `input_file_3.png`) - Contemporary red sofa
5. `blue_cradle.png` (or `input_file_4.png`) - Royal blue tufted baby cradle
6. `green_armchair.png` (or `input_file_5.png`) - Emerald green nested swivel armchair

The website implements a robust fallback engine:
- If a local image is found in this directory, it is displayed immediately.
- If the directory is empty or a file is missing, a beautiful, high-resolution premium placeholder is automatically displayed so the website remains pristine.
