# Dr. Paws: Miso & Pete’s Vet Skills Lab

A browser based learning game for elementary learners, built with HTML, CSS, and JavaScript. It starts fresh on each visit and uses no login or student account.

## Play

Open `index.html` in a modern browser. Create a helper avatar, then choose Miso the cat or Pete the giraffe. Both cases use the same sequence: notice a symptom, complete a page-by-page checkup with a tummy or leg inspection, stethoscope, and scale, study an X-ray, read five treatment cards, take a five-question quiz, choose the vet team’s plan, complete a hands-on treatment activity, and write a Doctor’s Note that is saved in the casebook.

## Upload the game to GitHub Pages

The easiest upload uses the self-contained game file. Its styles, code, and character images are included in the HTML, so it can run by itself.

1. In this project, open the `outputs` folder and make a copy of `Pawprint-Planet.html`. Rename the copy to `index.html`.
2. On GitHub, create a repository for the game.
3. In the repository, choose **Add file → Upload files**. Upload `index.html` and this `README.md` to the repository’s top level, then commit the changes. GitHub Pages looks for `index.html` at the top level of the publishing folder.
4. Open **Settings → Pages**. Under **Build and deployment**, choose **Deploy from a branch**. Select the `main` branch and the `/(root)` folder, then choose **Save**.
5. When GitHub finishes publishing, open the site address shown on the Pages settings screen. A project site usually has an address like `https://YOUR-USERNAME.github.io/REPOSITORY-NAME/`.

For an editable source upload instead, add `index.html`, `styles.css`, `game-enhancements.css`, `game.js`, and the complete `assets` folder to the repository root. Keep those names and locations together so the game can find its images and styles.

See GitHub’s current guides for [configuring a publishing source](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site) and [troubleshooting a missing Pages home page](https://docs.github.com/en/pages/getting-started-with-github-pages/troubleshooting-404-errors-for-github-pages-sites).

For Miso, the learner inspects a clean, closed purple bruise on her broken front leg, records the wound type, color, and story on a sticky note, then studies a two-view leg X-ray and practices applying three simulated cast layers: stockinette, cast padding, and fiberglass shell. For Pete, the learner examines his uncomfortable tummy, records the concern on a sticky note, and views a simulated abdominal X-ray. Pete’s treatment cards and quiz are specific to stomach discomfort. The learner moves a spoon to a bowl of pretend vet-selected medicine and then to Pete’s mouth. A second sticky note records the heartbeat beside the first note throughout the rest of the case.

The Doctor’s Note has a free-form field for an at-home plan. The learner’s text is saved with the patient’s casebook entry for future reference during the current session. Pete’s scale reading is a pretend 2,600 lb for this classroom simulation.

The cast and medicine interactions are simplified visual simulations. They do not teach real treatment technique, medicine selection, or dosing. A real veterinarian and animal-care team examine animals, interpret images, and choose care. Children should tell a grown-up if an animal is hurt or unwell.

The treatment facts for Miso are based on the [MSD Veterinary Manual’s cat fracture overview](https://www.msdvetmanual.com/cat-owners/bone-joint-and-muscle-disorders-of-cats/bone-disorders-in-cats) and its [professional overview of fractures in dogs and cats](https://www.msdvetmanual.com/musculoskeletal-system/osteopathies-in-small-animals/bone-fractures-in-dogs-and-cats). Bruise information follows the [Merck Veterinary Manual’s overview of contusions in animals](https://www.merckvetmanual.com/musculoskeletal-system/musculoskeletal-system-introduction/muscle-disorders-in-animals). The abdominal exam and image lesson are classroom simplifications informed by the [Merck Veterinary Manual’s digestive-system overview](https://www.merckvetmanual.com/digestive-system/digestive-system-introduction/the-digestive-system-in-animals) and its [overview of diagnostic imaging](https://www.merckvetmanual.com/clinical-pathology-and-procedures/diagnostic-imaging/overview-of-diagnostic-imaging-of-animals). Pete’s pretend scale example uses the [Giraffe Conservation Foundation’s average adult male weight](https://giraffeconservation.org/wp-content/uploads/2016/02/GCF-Giraffe-booklet-2019-LR-spreads-c-GCF.pdf) as a classroom reference. The display fonts load from Google Fonts when the device is online; gameplay itself uses local files.
