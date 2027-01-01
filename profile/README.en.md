![G-Bible · AL-1S Android Automation](https://raw.githubusercontent.com/G-Bible/.github/main/profile/banner.svg)

[简体中文](https://github.com/G-Bible) · **English**

G-Bible maintains **[AL-1S](https://github.com/G-Bible/al1s-platform/blob/main/README.en.md)**, a self-hosted platform for automating Android devices. View a phone's screen, edit Maa scripts and schedule tasks from your browser. When a task fails, use screenshots and diagnostic records to trace what happened.

Connect devices over ADB from a Linux host, or install the Android terminal on a phone to connect it directly to the platform. Optional bots support QQ chat, image generation and image search. Notification rules can route matching Discord messages to QQ or email.

## Where to start

| Goal | Repository | Guide |
| --- | --- | --- |
| Host the platform and configure scheduling, storage and notifications | [al1s-platform](https://github.com/G-Bible/al1s-platform) | [Build and deploy](https://github.com/G-Bible/al1s-platform/blob/main/README.en.md#build-and-deploy) |
| Work on the web UI, script editor or task center | [al1s-frontend](https://github.com/G-Bible/al1s-frontend) | [Find the code behind a page](https://github.com/G-Bible/al1s-frontend/blob/main/README.en.md#find-the-code-behind-a-page) |
| Connect devices and build a terminal image or mobile app | [al1s-terminal](https://github.com/G-Bible/al1s-terminal) | [Linux](https://github.com/G-Bible/al1s-terminal/blob/main/README.en.md#linux-terminal-container) · [Android](https://github.com/G-Bible/al1s-terminal/blob/main/README.en.md#android-apk) |
| Verify changes and manage automated tests | [test-platform](https://github.com/G-Bible/test-platform) | [Select tests by change](https://github.com/G-Bible/test-platform/blob/main/README.en.md#select-tests-by-change) · [Case center](https://github.com/G-Bible/test-platform/blob/main/README.en.md#case-center) |

## Get the source

A recursive clone checks out the platform together with the frontend and terminal versions it pins.

```sh
git clone --recurse-submodules https://github.com/G-Bible/al1s-platform.git AL1S
```

To run automated tests, clone the test platform from the same parent directory so that `AL1S/` and `test-platform/` sit side by side.

```sh
git clone https://github.com/G-Bible/test-platform.git test-platform
```

[Developer guide](https://github.com/G-Bible/al1s-platform/blob/main/docs/README.md) · [Architecture](https://github.com/G-Bible/al1s-platform/blob/main/docs/design.md) · [Report an issue](https://github.com/G-Bible/al1s-platform/issues)
