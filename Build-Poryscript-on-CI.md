If you added [Poryscript](https://github.com/huderlem/poryscript) to your project, chances are that your project will fail due to the Makefile changes causing it to error and cease building.

If you wish to stop poryscript from preventing your ROM from building (which can be important for when you're working on a team), you can simply add the following to `.github/workflows/build.yaml`:

```
      - name: Poryscript Download
        uses: robinraju/release-downloader@v1
        with:
          repository: 'huderlem/poryscript'
          latest: true
          fileName: 'poryscript-linux.zip'
          extract: true
          out-file-path: 'tools'

      - name: Poryscript Install
        run: |
          sudo mv tools/poryscript-linux tools/poryscript
          sudo chmod +x tools/poryscript/poryscript    
```
You should add this before the `ROM` section of `build.yaml`. This is so that the CI will create Poryscript before building the ROM. As such, your `build.yaml` should look something like [this](https://raw.githubusercontent.com/RubyRaven6/pokemon-world-tournament/1cb34fb935d42a39a605337e691ce9ea13ce9ec5/.github/workflows/build.yml). Take note that indentation is key when writing.

If you're successful, when you push your project to Github, it should look like this when you view the build under `Actions`:

![Screen Shot 2025-03-08 at 11 50 46 AM](https://github.com/user-attachments/assets/0aa75966-7d94-408a-950e-d0e4b9e3ce17)
*Kindly note that `Tests` is a build action on pokeemerald-expansion only.*

**Credits:**
iriv24