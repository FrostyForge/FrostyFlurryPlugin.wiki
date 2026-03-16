# Introduction

The most exciting feature Flurry provides is a nice little button that exports your current project and launches a Kyber server via their CLI. There are a couple prerequisite steps for this feature to work. This article is a step-by-step guide from first download to customizing your server before launch.

# Setup Instructions

## Step 0: Background

I assume you are already a user of

1. Frosty Editor
2. Kyber Launcher

If you are not already familiar with these programs, please take a few minutes to get used to navigating these programs.

> [!IMPORTANT]
> Flurry only supports the stock version of `v1.0.6.3` of Frosty Editor. Custom forks or other versions of Frosty are not supported.

## Step 1: Download Required Software

- Download the [latest release](https://github.com/AdamRaichu/FrostyFlurryPlugin/releases/latest) of `FlurryEditorPlugin.dll`.
- Download the latest version of the Kyber CLI appropriate for your operating system: ([Windows](https://api.prod.kyber.gg/download/kyber-cli-win64.zip?branch=main), [Linux](https://api.prod.kyber.gg/download/kyber-cli-linux64.zip?branch=main))

## Step 2: File Installation

- Place `FlurryEditorPlugin.dll` in the `Plugins` folder of your Frosty Editor installation.
- Extract the Kyber CLI somewhere you won't accidentally delete it. Make sure all 4 files from the zip are stored in the same folder.

## Intermission: Sanity Check

If you want to make sure you've properly followed the directions up to this point, open Frosty. You should see a new icon (export) in the top left of your screen, next to the "Save as" icon.

## Step 3: Locate Kyber CLI

- Open Frosty Editor and press the Kyber "Launch" button. This will prompt you to "open" an exe file in file explorer. 
- Navigate to where you stored the Kyber CLI in step 2. Select `kyber_cli.exe` (NOT either of the Maxima executables).

> [!NOTE]
> You may be prompted to allow `maxima-bootstrap.exe` to run as admin. Accepting this prompt is required to launch Kyber. You will likely be prompted every time you switch between the Kyber launcher and the CLI because each have their own Maxima installation.

Yay, you did it! You should now be able to press that Launch button to start a Kyber server. You can press the Kyber-esque cog to configure the launch options (e.g. mode, map, and load order). See [TODO: LINKME] *Kyber Launch Configuration Guide* for details on those options.