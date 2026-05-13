# Lobitania-Jessica_LW2A_Plant_Species_Image_Classification

## A. Project Overview

### ● Brief Description of the Project

This project centers around the development of an image classification model utilizing an extensive, hand-curated dataset of 20 native and commonly cultivated tree species in the Philippines. The dataset was systematically collected, organized, and cleaned before being fed into Google Teachable Machine for training. 

The primary objective of this laboratory exercise is to observe how machine learning models analyze visual patterns (like leaf shapes, bark textures, and fruit colors) to differentiate between distinct, yet sometimes visually similar, plant classes. It serves as a practical exploration of computer vision and dataset management.

### ● Purpose of the Image Classification Model

The purpose of this model is:

- To successfully classify 20 different Philippine tree species from standalone images.
- To understand the relationship between dataset volume/quality and the resulting classification accuracy.
- To practically apply machine learning concepts by training, tuning parameters, and testing an AI model using Google Teachable Machine.

## B. Plant Species Overview

Below are the 20 plant species used in this image classification project. Each species includes one representative image and a short description.

---

### 1. Narra

![Narra](images/001_Narra_Pterocarpus_indicus/00001_gov_101d86ec9cba.jpg)

- Common Name: Narra / Philippine Rosewood
- Scientific Name: Pterocarpus indicus
- Description: The national tree of the Philippines, Narra is a magnificent deciduous tree recognized for its sweeping crown, fragrant yellow blossoms, and exceptionally durable, reddish hardwood timber.

---

### 2. Rain Tree / Acacia

![Rain Tree](images/002_Acacia_Samanea_saman/00001_gov_0059fdb1fb62.jpg)

- Common Name: Rain Tree / Acacia
- Scientific Name: Samanea saman
- Description: A massive canopy tree featuring an umbrella-like spread. Its leaves famously fold during rainy weather and approaching dusk, providing vast, cooling shade.

---

### 3. Mango Tree

![Mango Tree](images/003_Mango_Mangifera_indica/00001_picturethisa_219864a99feb.jpg)

- Common Name: Mango Tree
- Scientific Name: Mangifera indica
- Description: A staple tropical fruit tree cultivated for its sweet, fleshy drupes. It has a dense, dark green evergreen canopy and a sturdy, robust trunk.

---

### 4. Coconut Palm

![Coconut Palm](images/004_Coconut_Cocos_nucifera/00001_britannica_9ad42ed3186c.jpg)

- Common Name: Coconut Palm
- Scientific Name: Cocos nucifera
- Description: Widely known as the "Tree of Life," this tall, unbranched palm produces large pinnate leaves at its crown and yields versatile, nutrient-dense fruits.

---

### 5. Banaba

![Banaba](images/005_Banaba_Lagerstroemia_speciosa/00002_lazcdn_e2ba45ca1766.jpg)

- Common Name: Banaba / Queen's Crape Myrtle
- Scientific Name: Lagerstroemia speciosa
- Description: A gorgeous flowering tree celebrated for its vibrant purplish-pink flower clusters and medicinal leaves, which are traditionally used for managing blood sugar levels.

---

### 6. Ipil-ipil

![Ipil-ipil](images/006_Ipil-ipil_Leucaena_leucocephala/00002_dilmahtea_ed272a719606.jpg)

- Common Name: Ipil-ipil / White Lead Tree
- Scientific Name: Leucaena leucocephala
- Description: A fast-growing, nitrogen-fixing tree with delicate bipinnate leaves and white spherical flower heads, heavily utilized in reforestation and as animal fodder.

---

### 7. Gmelina

![Gmelina](images/007_Gmelina_Gmelina_arborea/00001_lucidcentral_35f693162095.jpg)

- Common Name: Gmelina / White Teak
- Scientific Name: Gmelina arborea
- Description: A rapidly growing deciduous tree featuring broad, heart-shaped leaves and yellow-brown flowers. It is widely planted for commercial timber utility.

---

### 8. Big-Leaf Mahogany

![Big-Leaf Mahogany](images/008_Mahogany_Swietenia_macrophylla/00001_shopify_0f1ee5629139.jpg)

- Common Name: Big-Leaf Mahogany
- Scientific Name: Swietenia macrophylla
- Description: An economically vital timber tree with a straight trunk, rough dark bark, and large woody seed pods that split to release characteristic winged seeds.

---

### 9. Talisay

![Talisay](images/009_Talisay_Terminalia_catappa/00001_tumblr_09b36d1939fe.jpg)

- Common Name: Talisay / Indian Almond
- Scientific Name: Terminalia catappa
- Description: A common coastal tree notable for its tiered, horizontal branching. Its broad, leathery leaves turn brilliant shades of red and copper before dropping.

---

### 10. Santol

![Santol](images/010_Santol_Sandoricum_koetjape/00001_pbase_49b19862cc07.jpg)

- Common Name: Santol / Cotton Fruit
- Scientific Name: Sandoricum koetjape
- Description: A prominent tropical fruit tree bearing rounded fruits with sweet-sour pulp segments, characterized by deeply veined foliage.

---

### 11. Guava Tree

![Guava Tree](images/011_Guava_Psidium_guajava/00001_richardlyons_46e97c8c9965.jpg)

- Common Name: Guava Tree
- Scientific Name: Psidium guajava
- Description: A resilient, small tree easily identified by its smooth, peeling copper-colored bark, aromatic leaves, and vitamin C-rich edible fruits.

---

### 12. Jackfruit Tree

![Jackfruit Tree](images/012_Jackfruit_Artocarpus_heterophyllus/00001_richardlyons_1c9868166645.jpg)

- Common Name: Jackfruit Tree
- Scientific Name: Artocarpus heterophyllus
- Description: Famous for bearing the world's largest tree-borne fruits, which emerge directly from its trunk and main branches (cauliflory), paired with dark, glossy leaves.

---

### 13. Avocado Tree

![Avocado Tree](images/013_Avocado_Persea_americana/00001_eurekafarms_590074f12693.jpg)

- Common Name: Avocado Tree
- Scientific Name: Persea americana
- Description: An evergreen canopy tree cultivated globally for its rich, single-seeded berries loaded with healthy fats. It thrives in well-drained tropical environments.

---

### 14. Calamansi

![Calamansi](images/014_Calamansi_Citrus_microcarpa/00001_com_2dbb7d55df9a.jpg)

- Common Name: Calamansi / Philippine Lime
- Scientific Name: Citrus microcarpa
- Description: A highly popular, small citrus tree producing intensely fragrant white blossoms and small, tart green-to-orange fruits essential to Philippine cuisine.

---

### 15. Balete

![Balete](images/015_Balete_Tree_Ficus_microcarpa/00001_wulalagarden_782a0610f610.jpg)

- Common Name: Balete / Philippine Banyan
- Scientific Name: Ficus microcarpa
- Description: A species of strangler fig deeply rooted in local folklore. It often begins as an epiphyte, eventually dropping an intricate matrix of aerial roots.

---

### 16. Molave

![Molave](images/016_Molave_Vitex_parviflora/00001_ateneo_c92ffb11353c.jpg)

- Common Name: Molave / Philippine Teak
- Scientific Name: Vitex parviflora
- Description: A highly valued, native hardwood tree protected for its dense, naturally termite-resistant yellowish timber, commonly found in limestone forests.

---

### 17. Mangosteen

![Mangosteen](images/017_Mangosteen_Garcinia_mangostana/00001_draxe_edee99e448f8.jpg)

- Common Name: Mangosteen
- Scientific Name: Garcinia mangostana
- Description: Often dubbed the "Queen of Fruits," this tropical evergreen produces dark purple fruits with incredibly sweet, snow-white, juicy segments.

---

### 18. Agoho

![Agoho](images/018_Agoho_Casuarina_equisetifolia/00001_gov_1af1ba67d4de.jpg)

- Common Name: Agoho / Beach She-Oak
- Scientific Name: Casuarina equisetifolia
- Description: Visually resembling a pine tree with fine, needle-like green branchlets and small cone-like fruits, Agoho is an exceptionally hardy coastal species.

---

### 19. Fire Tree

![Fire Tree](images/019_Fire_Tree_Delonix_regia/00001_eurekafarms_324660f8d2c9.jpg)

- Common Name: Fire Tree / Royal Poinciana
- Scientific Name: Delonix regia
- Description: Renowned for its spectacular, fiery red and orange summer floral displays that cover its spreading umbrella-shaped crown.

---

### 20. Duhat

![Duhat](images/020_Duhat_Syzygium_cumini/00001_etsystatic_76207c88fc74.jpg)

- Common Name: Duhat / Java Plum
- Scientific Name: Syzygium cumini
- Description: A fast-growing tropical tree that produces sweet-astringent, deep purple berries known for leaving a distinct dark purple stain on the tongue.

---

## C. Model Training Details

- **Epochs:** 100
  (Number of times the model looks through the entire dataset during training)

- **Batch size:** 16  
  (Number of images processed at the same time before updating the model)

- **Learning rate:** 0.001  
  (Controls how quickly the model adjusts its learning each step)

- **Number of images per class:** ~250  
  (Each plant species has roughly 250 images in the dataset)

![Model Training Details](model_training_details/mdt-1.png)

---

## D. Model Evaluation

---

### 1. Confusion Matrix

![Confusion Matrix](model_evaluation/confusion_matrix.png)

---

### 2. Accuracy per Class

![Accuracy per Class](model_evaluation/accuracy_per_class.png)

---

### 3. Overall Model Accuracy

![Overall Accuracy](model_evaluation/accuracy_per_epoch.png)

---

## E. Model Testing

### Test 1
![Test 1](preview_test_images/001.png)

### Test 2
![Test 2](preview_test_images/003.png)

### Test 3
![Test 3](preview_test_images/004.png)

### Test 4
![Test 4](preview_test_images/005.png)

### Test 5
![Test 5](preview_test_images/006.png)

### Test 6
![Test 6](preview_test_images/008.png)

### Test 7
![Test 7](preview_test_images/009.png)

### Test 8
![Test 8](preview_test_images/010.png)

### Test 9
![Test 9](preview_test_images/011.png)

### Test 10
![Test 10](preview_test_images/012.png)

---

## Reflection Questions

### 1. How did the number of images per class affect your model's accuracy?

Answer: The volume of images played a massive role in stabilization. Classes that hit the 250+ image mark with good variety were recognized with much higher confidence. When classes had slightly fewer or lower quality images, the model's certainty dropped noticeably. This proves that deep learning models absolutely crave data volume to generalize well, and maintaining an equal balance prevents the AI from becoming biased toward the most populated class.

---

### 2. Which plant species were most commonly misclassified and why?

Answer: The model struggled most with distinguishing trees that share generic green canopy structures or similar leaf clusters (for example, misidentifying a generic Mango tree branch with an Avocado tree branch). This happens because without clear distinguishing features like fruits or distinct flowers in the frame, the AI relies purely on leaf texture and color, which can look identical under certain lighting conditions.

---

### 3. How did changing the epochs, batch size, or learning rate affect the training results?

Answer: 
- Epochs: Pushing epochs to 100 allowed the model to thoroughly learn the dataset, though I noticed that accuracy plateaued towards the end, signaling that further epochs might just lead to overfitting.
- Batch size: Using 16 meant the model updated its parameters frequently, making the learning curve relatively smooth without requiring massive memory overhead.
- Learning rate: A rate of 0.001 struck a perfect balance. It was small enough to ensure the model didn't wildly overshoot the optimal weights, but large enough to converge within a reasonable timeframe.

---

### 4. What challenges did you encounter during dataset collection and labeling?

Answer: 
- The automated downloader occasionally pulled irrelevant images (like illustrations, zoomed-in bark, or completely unrelated objects sharing a keyword). 
- Cleaning the dataset manually was tedious but necessary to ensure the AI didn't learn from "garbage" data. 
- Ensuring strict folder naming conventions was critical so that the classes didn't get mixed up before feeding them into Teachable Machine.

---

### 5. If you were to improve your model, what specific changes would you make and why?

Answer: 
- I would rigorously clean the dataset further by manually cropping images so the plant feature fills the frame.
- I would introduce diverse angles (e.g., specific shots of bark, close-ups of leaves, and full tree profiles) rather than generic internet search results.
- Finally, I'd apply data augmentation (flipping, rotating, adjusting contrast) to artificially expand the dataset and force the model to learn the true structural features of the plants rather than just memorizing the exact orientation of the training photos.

---

## Submission Checklist ✅

- [x] **20 related plant species proposed**  
  See [Section B: Plant Species Overview](#b-plant-species-overview) for details.

- [x] **Minimum 250 images per species**  
  Images are stored in the [`images/`](images/) folder.

- [x] **Model trained using Teachable Machine**  
  Training details are in [Section C: Model Training Details](#c-model-training-details).

- [x] **Under-the-hood evaluation screenshots**  
  Confusion matrix, per-class accuracy, and overall accuracy are in [Section D: Model Evaluation](#d-model-evaluation).

- [x] **10 preview testing screenshots**  
  See [Section E: Model Testing](#e-model-testing) for all screenshots.

- [x] **Model exported and saved**  
  Exported model files are in the [`models/`](models/) folder.

- [x] **GitHub repository with complete README.md**  
  You are currently viewing it here! ✅

- [x] **All files and screenshots uploaded and documented**  
  Check [`images/`](images/), [`models/`](models/), [`model_training_details/`](model_training_details/), [`model_evaluation/`](model_evaluation/) and [`preview_test_images/`](preview_test_images/) folders for completeness.