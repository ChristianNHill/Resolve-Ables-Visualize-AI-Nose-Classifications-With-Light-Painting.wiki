# Securing the Wio Terminal in the Top Holder

Securing the Wio Terminal in the top housing is a bit of a dance. I recommend first pressing the side of the terminal with the blue button into the holder first:
![F2C8Y86L9WSLMR3](https://user-images.githubusercontent.com/22805894/201592377-c55c6cde-b1c0-40ac-98ef-afe558f81844.jpeg)

then gently massage the rest of the device until it's secured:
![FSRJY26L9WSLMRK](https://user-images.githubusercontent.com/22805894/201592375-56be56a0-0713-483b-83c6-f6ce37a7fd0b.jpeg)


The back of the top holder has a little bit of a lip so that the device won't fall or pop out when being moved.
![FNNJ26PL9WSLMR5](https://user-images.githubusercontent.com/22805894/201592474-f1ad5732-80ac-410b-bb88-5b93ebf78cd3.jpeg)

# Securing the Bottom Plate to the Wio Terminal
![F9F2PSJL9WSLMRJ](https://user-images.githubusercontent.com/22805894/201593087-6497e949-4dad-4e6f-a71b-e5271809582a.jpeg)


Once you have the Wio Terminal fully secured in the top holder, place the bottom plate on the back of the Wio terminal with the curved surface facing upward:

![F4WGLE6L9WSLMRA](https://user-images.githubusercontent.com/22805894/201592585-703918eb-304d-4ff1-bf04-83b06036ceb5.jpeg)

Use the M2 screws to secure the plate to the Wio terminal - don't tighten the screws too much as they can eat through the TPU and ruin the print. Also, locate the four other holes in the bottom plate, they are important for the next steps.

# Sewing the Wio Terminal to the Compression Glove
![F8DODTWL9WSLMRB](https://user-images.githubusercontent.com/22805894/201593165-77ca8019-d837-4b79-af8b-7467502df4ec.jpeg)
Before sewing the Wio Terminal to the glove, I recommend putting on the glove and placing the terminal on your wrist. Then use a chalk marker to identify all four locations where you need to sew, this will allow for the glove to stretch naturally when wearing the sewn device. Sew the bottom plate to the glove:
![FF7NBRXL9WSLMQY](https://user-images.githubusercontent.com/22805894/201592946-e2ee1482-4668-4b7c-9a3e-212c3dea67e0.jpeg) ![FSD6BCRL9WSLMR1](https://user-images.githubusercontent.com/22805894/201592935-c6c3cd7f-6f90-45cc-b1bf-b57232fd48dd.jpeg)

And check that it sits similarly to mine:

![F8DODTWL9WSLMRB](https://user-images.githubusercontent.com/22805894/201593215-5fe942d0-8435-45df-8935-031e33b310b4.jpeg)

![F9F2PSJL9WSLMRJ](https://user-images.githubusercontent.com/22805894/201593633-1b4128bb-38fd-4663-9f80-23969cc30dfc.jpeg)

# Training the AI Nose

![F606L1VLA13RAE4](https://user-images.githubusercontent.com/22805894/201593869-d984212b-ef26-450f-85cd-d0f269edbc01.jpeg)

To train the AI nose, I recommend following [this excellent tutorial by Shawn Hymel](https://www.digikey.com/en/maker/projects/how-to-make-an-ai-powered-artificial-nose/3fcf88a89efa47a1b231c5ad2097716a), he has the Python and Arduino scripts to collect, clean, and use the data to train the ML model. However, in Shawn's tutorial he uses several different sensors to train his model. If you're following this Instructable, you'll need to download the zip file included in this step as the python and .ino files are edited by me to handle the data obtained by one multi-channel sensor.

The "wio_terminal_artificial_nose_live_inference.ino" file is where you'll change how the Wio Terminal visualizes the classification. As you can see in lines 176, 182, 188 in Figure 1, I trained my model on creed, ambient, and eucalyptus smells. you'll need to change/add/remove those to whatever smells you used when training your classifier. You can also change what colors are visualized by changing the "TFT_COLOR" reference to whatever you want.

You can download the zip file with all the code in the main repository of this GitHub.

# Securing the Sensor to the 3D Printed Nose

The 3D-printed nose is purely decorative and won't greatly change the performance of the AI nose. If you want to attach the sensor to the nose, I used a little bit of hot glue on the Grove JST plug on the multichannel sensor and had no issues with the sensor coming loose.
![FDGZKA7L9WSLMR2](https://user-images.githubusercontent.com/22805894/201594066-a8771b72-95d0-4e88-ba45-158e1d02a72c.jpeg)

# Preparing the Wearable Power Bank
![FAJUMA8L9WSLMR9](https://user-images.githubusercontent.com/22805894/201594180-d57ebe87-8841-47e9-a976-83f4b427c4b0.jpeg)

If you want to use the AI nose away from your computer, I recommend using a wearable power bank. For my power banks, I really like to use the SP Connect brand of universal phone holders. All you need to do is remove the backing off of the universal interface and stick it to the battery pack (Figure 2):
![FB8NL5NL9WSLMR6](https://user-images.githubusercontent.com/22805894/201594296-c069f770-e23b-441c-b68c-717bb07e9bc2.jpeg)

Then attach the interface to the armband (Figure 3).

![FEIKO3DL9WSLMRG](https://user-images.githubusercontent.com/22805894/201594459-fe85c48f-02d2-4a50-94e7-ae6ca8b7f325.jpeg)

# Done!

You now have your AI nose ready to light paint! I recommend using a light painting app on your phone or looking up "DSLR light painting settings" on Google to create visualizations of your AI nose classifications. Have fun!
