# Booth for Two

A photo booth for two people in two different places. You both step into the same booth, see and hear each other, and a shared countdown takes 4 photos. Each of you gets the same classic 2×6 photo strip.

## Put it online (free, about 5 minutes)

The camera only works on an `https://` page, so the site needs hosting. It's one file (`index.html`).

**Option A: GitHub Pages**
1. Make a new public repository on github.com, for example `booth`.
2. Click **Add file → Upload files** and upload `index.html`.
3. Go to **Settings → Pages**, set *Source* to **Deploy from a branch**, branch `main`, folder `/ (root)`, then click **Save**.
4. After a minute your booth is live at `https://YOUR-USERNAME.github.io/booth/`.

**Option B: Netlify Drop**
1. Go to app.netlify.com/drop and sign in.
2. Drag the `booth-for-two` folder onto the page. You get an `https://….netlify.app` link.

## Using it

1. Open your site, type your name, and click **Open the booth**. Allow the camera and microphone.
2. Copy the invite link and send it to your person. The link stays the same every time you open your booth.
3. They open the link and click **Step inside**. The curtains open and you can see and hear each other.
4. Pick your settings. Either of you can change them, and the change shows on both screens:
   - **Seating:** *Together* cuts you both out and sits you on one bench in front of a backdrop. *Side by side* splits the frame like two booths pushed together.
   - **Backdrop, Film** (colour, black & white, vintage), **Paper colour, Caption**
5. Either of you presses **Take 4 photos** (or the space bar). You both get the same countdown. Then the strip slides out of the slot on both sides.
6. **Download strip** gives you the strip as a PNG. **4×6 print** puts two strips on one 4×6 photo, like a real booth. Any photo kiosk can print it.

The strip footer shows your caption, the date, and both of your local times, for example *Singapore 9:14 pm · London 1:14 pm*.

## Good to know

- **Best browsers:** Chrome or Edge on a laptop. Safari and phones work too, but *Together* mode works its cut-outs harder there.
- **Together mode** runs a small AI model in your browser (Google MediaPipe) to cut each of you out. It loads the first time you use it. If your device can't run it, or it can't find a person in the frame, the booth switches to side by side.
- **Privacy:** video, audio and photos go straight between your two browsers. The free PeerJS server only helps the two browsers find each other. Your strips are saved only in your own browser, under *Our strips*. Download the ones you want to keep.
- **Can't connect?** Some networks (strict office or university Wi-Fi, some mobile carriers) block direct connections. Try a different network or a phone hotspot first. If that fixes it, add a TURN relay server: create a free account at a TURN provider such as metered.ca, then paste the server details into the `ICE` list near the top of the `<script type="module">` in `index.html`.
- **Testing alone:** add `?demo` to the address (for example `…/?demo` and `…/?room=CODE&demo` in two tabs). It replaces the camera with an animated stand-in.
