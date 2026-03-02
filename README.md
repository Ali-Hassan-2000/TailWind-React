# TailwindCSS v4 + React — Complete Reference

> Full documentation for using TailwindCSS v4 with React (Vite).

---

## Table of Contents

1. [Installation (React + Vite)](#1-installation-react--vite)
2. [Core Concepts](#2-core-concepts)
3. [Utility Classes Reference](#3-utility-classes-reference)
4. [Variants (States & Conditions)](#4-variants-states--conditions)
5. [Responsive Design & Breakpoints](#5-responsive-design--breakpoints)
6. [Container Queries](#6-container-queries)
7. [Dark Mode](#7-dark-mode)
8. [Theme Customization (@theme)](#8-theme-customization-theme)
9. [Adding Custom Styles](#9-adding-custom-styles)
10. [Custom Utilities (@utility)](#10-custom-utilities-utility)
11. [Custom Variants (@custom-variant)](#11-custom-variants-custom-variant)
12. [Functions & Directives](#12-functions--directives)
13. [Arbitrary Values](#13-arbitrary-values)
14. [Class Detection & @source](#14-class-detection--source)
15. [Best Practices for React](#15-best-practices-for-react)

---

## 1. Installation (React + Vite)

### New Project

```bash
npm create vite@latest my-app -- --template react
cd my-app
npm install tailwindcss @tailwindcss/vite
```

### Existing Project

```bash
npm install tailwindcss @tailwindcss/vite
```

### Configure `vite.config.js`

```js
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'
import tailwindcss from '@tailwindcss/vite'

export default defineConfig({
  plugins: [
    tailwindcss(),
    react(),
  ],
})
```

### Add to `src/index.css`

```css
@import "tailwindcss";
```

### Start dev server

```bash
npm run dev
```

### First component

```jsx
export default function App() {
  return (
    <h1 className="text-3xl font-bold underline">
      Hello world!
    </h1>
  )
}
```

---

## 2. Core Concepts

### Utility-First Workflow

Style elements by composing small, single-purpose classes directly in JSX:

```jsx
<div className="mx-auto flex max-w-sm items-center gap-x-4 rounded-xl bg-white p-6 shadow-lg">
  <img className="size-12 shrink-0" src="/logo.svg" alt="Logo" />
  <div>
    <div className="text-xl font-medium text-black">ChitChat</div>
    <p className="text-gray-500">You have a new message!</p>
  </div>
</div>
```

### Why Utilities Over Inline Styles?

| Feature | Utilities | Inline Styles |
|---------|-----------|---------------|
| Design constraints | Yes (theme tokens) | No (arbitrary) |
| Hover/focus states | `hover:bg-sky-700` | Not possible |
| Responsive design | `md:flex` | Not possible |
| Dark mode | `dark:bg-gray-800` | Not possible |

---

## 3. Utility Classes Reference

### Layout

| Class | CSS Property |
|-------|-------------|
| `block` | `display: block` |
| `inline-block` | `display: inline-block` |
| `inline` | `display: inline` |
| `flex` | `display: flex` |
| `inline-flex` | `display: inline-flex` |
| `grid` | `display: grid` |
| `inline-grid` | `display: inline-grid` |
| `hidden` | `display: none` |
| `contents` | `display: contents` |

### Position

| Class | CSS Property |
|-------|-------------|
| `static` | `position: static` |
| `fixed` | `position: fixed` |
| `absolute` | `position: absolute` |
| `relative` | `position: relative` |
| `sticky` | `position: sticky` |

### Flexbox

```jsx
// Direction
<div className="flex flex-row">       // horizontal (default)
<div className="flex flex-col">       // vertical
<div className="flex flex-row-reverse"> // horizontal reversed
<div className="flex flex-col-reverse"> // vertical reversed

// Wrap
<div className="flex flex-wrap">
<div className="flex flex-nowrap">

// Grow & Shrink
<div className="flex-1">      // flex: 1 1 0%
<div className="flex-auto">   // flex: 1 1 auto
<div className="flex-initial"> // flex: 0 1 auto
<div className="flex-none">   // flex: none
<div className="grow">         // flex-grow: 1
<div className="shrink-0">    // flex-shrink: 0
```

### Grid

```jsx
// Columns
<div className="grid grid-cols-1">
<div className="grid grid-cols-2">
<div className="grid grid-cols-3">
<div className="grid grid-cols-4">
<div className="grid grid-cols-6">
<div className="grid grid-cols-12">
<div className="grid grid-cols-none">
<div className="grid grid-cols-subgrid">

// Rows
<div className="grid grid-rows-1">
<div className="grid grid-rows-3">
<div className="grid grid-rows-6">

// Span
<div className="col-span-2">    // span 2 columns
<div className="col-span-full"> // span all columns
<div className="col-start-2">   // start at column 2
<div className="col-end-4">     // end at column 4
<div className="row-span-2">    // span 2 rows
```

### Gap

```jsx
<div className="gap-0">     // 0px
<div className="gap-1">     // 0.25rem (4px)
<div className="gap-2">     // 0.5rem (8px)
<div className="gap-3">     // 0.75rem (12px)
<div className="gap-4">     // 1rem (16px)
<div className="gap-5">     // 1.25rem (20px)
<div className="gap-6">     // 1.5rem (24px)
<div className="gap-8">     // 2rem (32px)
<div className="gap-10">    // 2.5rem (40px)
<div className="gap-12">    // 3rem (48px)
<div className="gap-16">    // 4rem (64px)
<div className="gap-x-4">   // column gap only
<div className="gap-y-4">   // row gap only
```

### Alignment (Flex & Grid)

```jsx
// Justify Content (main axis)
<div className="justify-start">
<div className="justify-center">
<div className="justify-end">
<div className="justify-between">
<div className="justify-around">
<div className="justify-evenly">

// Align Items (cross axis)
<div className="items-start">
<div className="items-center">
<div className="items-end">
<div className="items-baseline">
<div className="items-stretch">

// Self alignment
<div className="self-auto">
<div className="self-start">
<div className="self-center">
<div className="self-end">
<div className="self-stretch">

// Place (shorthand)
<div className="place-items-center">
<div className="place-content-center">
```

### Spacing (Padding & Margin)

```jsx
// Padding
<div className="p-0">     // 0px all sides
<div className="p-1">     // 0.25rem (4px)
<div className="p-2">     // 0.5rem (8px)
<div className="p-4">     // 1rem (16px)
<div className="p-6">     // 1.5rem (24px)
<div className="p-8">     // 2rem (32px)
<div className="px-4">    // horizontal (left+right)
<div className="py-4">    // vertical (top+bottom)
<div className="pt-4">    // top only
<div className="pr-4">    // right only
<div className="pb-4">    // bottom only
<div className="pl-4">    // left only

// Margin (same scale, use m- prefix)
<div className="m-4">     // 1rem all sides
<div className="mx-auto"> // horizontal auto (centering)
<div className="my-4">    // vertical
<div className="mt-4">    // top
<div className="mr-4">    // right
<div className="mb-4">    // bottom
<div className="ml-4">    // left
<div className="-mt-4">   // negative margin top

// Space between children
<div className="space-x-4">  // horizontal gap between children
<div className="space-y-4">  // vertical gap between children
```

### Sizing

```jsx
// Width
<div className="w-0">       // 0px
<div className="w-1">       // 0.25rem
<div className="w-4">       // 1rem
<div className="w-8">       // 2rem
<div className="w-12">      // 3rem
<div className="w-16">      // 4rem
<div className="w-24">      // 6rem
<div className="w-32">      // 8rem
<div className="w-48">      // 12rem
<div className="w-64">      // 16rem
<div className="w-full">    // 100%
<div className="w-screen">  // 100vw
<div className="w-auto">    // auto
<div className="w-1/2">     // 50%
<div className="w-1/3">     // 33.333%
<div className="w-2/3">     // 66.667%
<div className="w-1/4">     // 25%
<div className="w-3/4">     // 75%

// Height (same scale with h-)
<div className="h-screen">  // 100vh
<div className="h-full">    // 100%
<div className="h-dvh">     // 100dvh (dynamic viewport)

// Size (sets both width and height)
<div className="size-12">   // w-12 + h-12

// Min/Max
<div className="min-w-0">
<div className="min-h-screen">
<div className="max-w-sm">    // 24rem
<div className="max-w-md">    // 28rem
<div className="max-w-lg">    // 32rem
<div className="max-w-xl">    // 36rem
<div className="max-w-2xl">   // 42rem
<div className="max-w-4xl">   // 56rem
<div className="max-w-7xl">   // 80rem
<div className="max-w-full">  // 100%
<div className="max-w-screen"> // 100vw
```

### Typography

```jsx
// Font Family
<p className="font-sans">    // system sans-serif
<p className="font-serif">   // system serif
<p className="font-mono">    // system monospace

// Font Size
<p className="text-xs">      // 0.75rem (12px)
<p className="text-sm">      // 0.875rem (14px)
<p className="text-base">    // 1rem (16px)
<p className="text-lg">      // 1.125rem (18px)
<p className="text-xl">      // 1.25rem (20px)
<p className="text-2xl">     // 1.5rem (24px)
<p className="text-3xl">     // 1.875rem (30px)
<p className="text-4xl">     // 2.25rem (36px)
<p className="text-5xl">     // 3rem (48px)
<p className="text-6xl">     // 3.75rem (60px)
<p className="text-7xl">     // 4.5rem (72px)
<p className="text-8xl">     // 6rem (96px)
<p className="text-9xl">     // 8rem (128px)

// With line-height modifier
<p className="text-sm/6">    // font-size: 0.875rem; line-height: 1.5rem
<p className="text-lg/7">    // font-size: 1.125rem; line-height: 1.75rem

// Font Weight
<p className="font-thin">        // 100
<p className="font-extralight">  // 200
<p className="font-light">       // 300
<p className="font-normal">      // 400
<p className="font-medium">      // 500
<p className="font-semibold">    // 600
<p className="font-bold">        // 700
<p className="font-extrabold">   // 800
<p className="font-black">       // 900

// Text Align
<p className="text-left">
<p className="text-center">
<p className="text-right">
<p className="text-justify">

// Text Color
<p className="text-black">
<p className="text-white">
<p className="text-gray-500">
<p className="text-red-600">
<p className="text-blue-500">
<p className="text-transparent">

// Text Decoration
<p className="underline">
<p className="overline">
<p className="line-through">
<p className="no-underline">

// Text Transform
<p className="uppercase">
<p className="lowercase">
<p className="capitalize">
<p className="normal-case">

// Letter Spacing
<p className="tracking-tighter">  // -0.05em
<p className="tracking-tight">    // -0.025em
<p className="tracking-normal">   // 0em
<p className="tracking-wide">     // 0.025em
<p className="tracking-wider">    // 0.05em
<p className="tracking-widest">   // 0.1em

// Line Height
<p className="leading-none">      // 1
<p className="leading-tight">     // 1.25
<p className="leading-snug">      // 1.375
<p className="leading-normal">    // 1.5
<p className="leading-relaxed">   // 1.625
<p className="leading-loose">     // 2

// Truncation
<p className="truncate">          // overflow:hidden + text-overflow:ellipsis + white-space:nowrap
<p className="line-clamp-2">      // limit to 2 lines
<p className="line-clamp-3">      // limit to 3 lines

// Whitespace
<p className="whitespace-normal">
<p className="whitespace-nowrap">
<p className="whitespace-pre">
<p className="whitespace-pre-line">
<p className="whitespace-pre-wrap">

// Word Break
<p className="break-normal">
<p className="break-words">
<p className="break-all">
```

### Colors (Full Palette)

Available for `text-`, `bg-`, `border-`, `ring-`, `fill-`, `stroke-`, etc:

```
slate    — gray-50 through gray-950
gray     — gray-50 through gray-950
zinc     — zinc-50 through zinc-950
neutral  — neutral-50 through neutral-950
stone    — stone-50 through stone-950
red      — red-50 through red-950
orange   — orange-50 through orange-950
amber    — amber-50 through amber-950
yellow   — yellow-50 through yellow-950
lime     — lime-50 through lime-950
green    — green-50 through green-950
emerald  — emerald-50 through emerald-950
teal     — teal-50 through teal-950
cyan     — cyan-50 through cyan-950
sky      — sky-50 through sky-950
blue     — blue-50 through blue-950
indigo   — indigo-50 through indigo-950
violet   — violet-50 through violet-950
purple   — purple-50 through purple-950
fuchsia  — fuchsia-50 through fuchsia-950
pink     — pink-50 through pink-950
rose     — rose-50 through rose-950
```

Shades: `50, 100, 200, 300, 400, 500, 600, 700, 800, 900, 950`

Plus: `black`, `white`, `transparent`, `current` (currentColor)

### Backgrounds

```jsx
<div className="bg-white">
<div className="bg-gray-100">
<div className="bg-blue-500">
<div className="bg-gradient-to-r from-cyan-500 to-blue-500">
<div className="bg-gradient-to-br from-purple-500 via-pink-500 to-red-500">

// Opacity
<div className="bg-blue-500/50">   // 50% opacity
<div className="bg-black/75">      // 75% opacity
```

### Borders

```jsx
// Width
<div className="border">       // 1px
<div className="border-0">    // 0px
<div className="border-2">    // 2px
<div className="border-4">    // 4px
<div className="border-8">    // 8px
<div className="border-t-2">  // top only 2px
<div className="border-r-2">  // right only 2px
<div className="border-b-2">  // bottom only 2px
<div className="border-l-2">  // left only 2px

// Color
<div className="border-gray-300">
<div className="border-red-500">
<div className="border-transparent">

// Style
<div className="border-solid">
<div className="border-dashed">
<div className="border-dotted">
<div className="border-none">

// Border Radius
<div className="rounded-none">   // 0px
<div className="rounded-sm">     // 0.125rem
<div className="rounded">        // 0.25rem
<div className="rounded-md">     // 0.375rem
<div className="rounded-lg">     // 0.5rem
<div className="rounded-xl">     // 0.75rem
<div className="rounded-2xl">    // 1rem
<div className="rounded-3xl">    // 1.5rem
<div className="rounded-full">   // 9999px (circle/pill)
<div className="rounded-t-lg">   // top corners only
<div className="rounded-r-lg">   // right corners only
<div className="rounded-b-lg">   // bottom corners only
<div className="rounded-l-lg">   // left corners only

// Ring (focus rings)
<button className="ring-2 ring-blue-500">
<button className="focus:ring-2 focus:ring-blue-500">
<button className="ring-offset-2 ring-offset-white">
```

### Shadows

```jsx
<div className="shadow-sm">
<div className="shadow">        // default
<div className="shadow-md">
<div className="shadow-lg">
<div className="shadow-xl">
<div className="shadow-2xl">
<div className="shadow-inner">
<div className="shadow-none">

// Colored shadows
<div className="shadow-lg shadow-blue-500/50">
```

### Opacity

```jsx
<div className="opacity-0">     // 0
<div className="opacity-5">     // 0.05
<div className="opacity-10">    // 0.1
<div className="opacity-25">    // 0.25
<div className="opacity-50">    // 0.5
<div className="opacity-75">    // 0.75
<div className="opacity-100">   // 1
```

### Overflow

```jsx
<div className="overflow-auto">
<div className="overflow-hidden">
<div className="overflow-visible">
<div className="overflow-scroll">
<div className="overflow-x-auto">
<div className="overflow-y-auto">
```

### Z-Index

```jsx
<div className="z-0">
<div className="z-10">
<div className="z-20">
<div className="z-30">
<div className="z-40">
<div className="z-50">
<div className="z-auto">
```

### Cursor

```jsx
<div className="cursor-auto">
<div className="cursor-default">
<div className="cursor-pointer">
<div className="cursor-wait">
<div className="cursor-text">
<div className="cursor-move">
<div className="cursor-not-allowed">
<div className="cursor-grab">
<div className="cursor-grabbing">
```

### Transitions & Animations

```jsx
// Transitions
<div className="transition">           // all properties
<div className="transition-colors">    // color properties
<div className="transition-opacity">   // opacity
<div className="transition-shadow">    // shadow
<div className="transition-transform"> // transform
<div className="transition-none">      // no transition

// Duration
<div className="duration-75">     // 75ms
<div className="duration-100">    // 100ms
<div className="duration-150">    // 150ms
<div className="duration-200">    // 200ms
<div className="duration-300">    // 300ms (default)
<div className="duration-500">    // 500ms
<div className="duration-700">    // 700ms
<div className="duration-1000">   // 1000ms

// Easing
<div className="ease-linear">
<div className="ease-in">
<div className="ease-out">
<div className="ease-in-out">

// Delay
<div className="delay-100">
<div className="delay-200">
<div className="delay-300">
<div className="delay-500">

// Animations
<div className="animate-spin">     // continuous rotation
<div className="animate-ping">     // ping/pulse effect
<div className="animate-pulse">    // fade in/out
<div className="animate-bounce">   // bouncing
<div className="animate-none">     // remove animation
```

### Transforms

```jsx
// Scale
<div className="scale-0">
<div className="scale-50">
<div className="scale-75">
<div className="scale-90">
<div className="scale-95">
<div className="scale-100">
<div className="scale-105">
<div className="scale-110">
<div className="scale-125">
<div className="scale-150">

// Rotate
<div className="rotate-0">
<div className="rotate-1">
<div className="rotate-2">
<div className="rotate-3">
<div className="rotate-6">
<div className="rotate-12">
<div className="rotate-45">
<div className="rotate-90">
<div className="rotate-180">
<div className="-rotate-45">   // negative rotation

// Translate
<div className="translate-x-4">
<div className="translate-y-4">
<div className="-translate-x-4">
<div className="-translate-y-1/2">  // -50%

// Origin
<div className="origin-center">
<div className="origin-top">
<div className="origin-top-right">
<div className="origin-right">
<div className="origin-bottom-right">
<div className="origin-bottom">
<div className="origin-bottom-left">
<div className="origin-left">
<div className="origin-top-left">
```

### Filters

```jsx
<div className="blur-sm">       // blur(4px)
<div className="blur">          // blur(8px)
<div className="blur-md">       // blur(12px)
<div className="blur-lg">       // blur(16px)
<div className="blur-xl">       // blur(24px)
<div className="blur-2xl">      // blur(40px)
<div className="blur-none">     // no blur

<div className="brightness-50">
<div className="brightness-75">
<div className="brightness-100">
<div className="brightness-125">
<div className="brightness-150">

<div className="grayscale">
<div className="grayscale-0">

<div className="backdrop-blur-sm">    // backdrop filter
<div className="backdrop-brightness-75">
```

### Aspect Ratio

```jsx
<div className="aspect-auto">
<div className="aspect-square">   // 1 / 1
<div className="aspect-video">    // 16 / 9
```

### Object Fit

```jsx
<img className="object-contain" />
<img className="object-cover" />
<img className="object-fill" />
<img className="object-none" />
<img className="object-scale-down" />
```

---

## 4. Variants (States & Conditions)

### Pseudo-Classes

```jsx
<button className="hover:bg-sky-700">       // mouse hover
<button className="focus:ring-2">           // keyboard focus
<button className="active:bg-sky-800">      // mouse down
<button className="visited:text-purple-600"> // visited link
<button className="disabled:opacity-50">    // disabled state
<input className="focus-visible:ring-2">    // keyboard focus only
<div className="first:pt-0">               // first-child
<div className="last:pb-0">                // last-child
<div className="odd:bg-gray-100">          // odd children
<div className="even:bg-white">            // even children
<input className="required:border-red-500"> // required field
<input className="invalid:border-red-500">  // invalid input
<input className="placeholder:text-gray-400"> // placeholder text
<input className="read-only:bg-gray-100">    // readonly input
```

### Group & Peer

```jsx
// Group — style children based on parent state
<div className="group">
  <p className="group-hover:text-white">Changes on parent hover</p>
</div>

// Named groups (for nested groups)
<div className="group/sidebar">
  <p className="group-hover/sidebar:text-white">Named group</p>
</div>

// Peer — style siblings based on sibling state
<input className="peer" />
<p className="peer-invalid:text-red-500">Error message</p>
```

### Data Attributes

```jsx
<div data-active className="data-[active]:bg-blue-500">
<div data-size="large" className="data-[size=large]:text-xl">
```

### ARIA States

```jsx
<div aria-expanded="true" className="aria-expanded:bg-gray-100">
<div aria-selected="true" className="aria-selected:font-bold">
<div aria-disabled="true" className="aria-disabled:opacity-50">
```

### Before & After

```jsx
<div className="before:content-['*'] before:text-red-500">
<div className="after:content-[''] after:block after:h-0.5 after:bg-blue-500">
```

### Stacking Variants

```jsx
<button className="dark:md:hover:bg-blue-600">
// dark mode + md breakpoint + hover state
```

---

## 5. Responsive Design & Breakpoints

### Default Breakpoints

| Prefix | Min Width | Pixels |
|--------|-----------|--------|
| `sm:` | 40rem | 640px |
| `md:` | 48rem | 768px |
| `lg:` | 64rem | 1024px |
| `xl:` | 80rem | 1280px |
| `2xl:` | 96rem | 1536px |

### Mobile-First Approach

Unprefixed = all screens. Prefixed = that breakpoint and up.

```jsx
// Stacked on mobile, side-by-side on md+
<div className="flex flex-col md:flex-row">
  <div className="w-full md:w-1/2">Left</div>
  <div className="w-full md:w-1/2">Right</div>
</div>

// 1 col mobile, 2 col tablet, 3 col desktop
<div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4">
  <div>Card</div>
  <div>Card</div>
  <div>Card</div>
</div>
```

### Max-Width Variants

```jsx
<div className="max-sm:hidden">    // hidden below 640px
<div className="max-md:flex-col">  // column layout below 768px
<div className="max-lg:text-sm">   // smaller text below 1024px
```

### Targeting a Range

```jsx
<div className="md:max-lg:flex"> // flex only between md and lg
```

### Arbitrary Breakpoints

```jsx
<div className="min-[320px]:text-center">
<div className="max-[600px]:bg-sky-300">
```

### Custom Breakpoints

```css
@import "tailwindcss";

@theme {
  --breakpoint-xs: 30rem;
  --breakpoint-3xl: 120rem;
}
```

```jsx
<div className="xs:grid-cols-2 3xl:grid-cols-6">
```

---

## 6. Container Queries

Style elements based on parent container size instead of viewport.

### Setup

```jsx
<div className="@container">
  <div className="flex flex-col @md:flex-row">
    {/* Switches to row at 448px container width */}
  </div>
</div>
```

### Container Breakpoints

| Variant | Min Width |
|---------|-----------|
| `@3xs:` | 16rem (256px) |
| `@2xs:` | 18rem (288px) |
| `@xs:` | 20rem (320px) |
| `@sm:` | 24rem (384px) |
| `@md:` | 28rem (448px) |
| `@lg:` | 32rem (512px) |
| `@xl:` | 36rem (576px) |
| `@2xl:` | 42rem (672px) |
| `@3xl:` | 48rem (768px) |
| `@4xl:` | 56rem (896px) |
| `@5xl:` | 64rem (1024px) |
| `@6xl:` | 72rem (1152px) |
| `@7xl:` | 80rem (1280px) |

### Named Containers

```jsx
<div className="@container/main">
  <div className="@container/sidebar">
    <div className="@sm/main:text-lg @sm/sidebar:text-sm">
      {/* Different sizes based on which container */}
    </div>
  </div>
</div>
```

---

## 7. Dark Mode

### Using `dark:` Variant

```jsx
<div className="bg-white dark:bg-gray-900">
  <h1 className="text-gray-900 dark:text-white">Title</h1>
  <p className="text-gray-600 dark:text-gray-400">Description</p>
</div>
```

### Toggle Dark Mode (React)

```jsx
function ThemeToggle() {
  const toggle = () => {
    document.documentElement.classList.toggle('dark')
  }
  return <button onClick={toggle}>Toggle Dark Mode</button>
}
```

Or use `prefers-color-scheme` (automatic based on OS setting):

```css
@import "tailwindcss";
/* Dark mode follows OS preference by default in v4 */
```

---

## 8. Theme Customization (@theme)

### Add Custom Colors

```css
@import "tailwindcss";

@theme {
  --color-brand-50: #eff6ff;
  --color-brand-100: #dbeafe;
  --color-brand-500: #3b82f6;
  --color-brand-600: #2563eb;
  --color-brand-700: #1d4ed8;
  --color-brand-900: #1e3a5f;
}
```

```jsx
<button className="bg-brand-500 hover:bg-brand-600 text-white">
  Brand Button
</button>
```

### Add Custom Fonts

```css
@theme {
  --font-display: "Satoshi", "sans-serif";
  --font-body: "Inter", "sans-serif";
}
```

```jsx
<h1 className="font-display text-4xl">Heading</h1>
<p className="font-body">Body text</p>
```

### Custom Spacing

```css
@theme {
  --spacing-18: 4.5rem;
  --spacing-72: 18rem;
  --spacing-84: 21rem;
  --spacing-96: 24rem;
}
```

### Custom Breakpoints

```css
@theme {
  --breakpoint-xs: 30rem;
  --breakpoint-3xl: 120rem;
}
```

### Custom Shadows

```css
@theme {
  --shadow-soft: 0 2px 15px -3px rgba(0, 0, 0, 0.07);
  --shadow-glow: 0 0 15px rgba(59, 130, 246, 0.5);
}
```

### Custom Animations

```css
@theme {
  --animate-fade-in: fade-in 0.3s ease-out;

  @keyframes fade-in {
    from { opacity: 0; transform: translateY(-10px); }
    to { opacity: 1; transform: translateY(0); }
  }
}
```

```jsx
<div className="animate-fade-in">Animated content</div>
```

### Override All Defaults

```css
@theme {
  --color-*: initial;        /* Remove all default colors */
  --color-primary: #3b82f6;  /* Only use your colors */
  --color-secondary: #10b981;
}
```

### Theme Namespace Reference

| Namespace | Generates |
|-----------|-----------|
| `--color-*` | `bg-*`, `text-*`, `border-*`, `ring-*`, etc. |
| `--font-*` | `font-*` families |
| `--text-*` | `text-*` sizes |
| `--font-weight-*` | `font-*` weights |
| `--tracking-*` | `tracking-*` letter spacing |
| `--leading-*` | `leading-*` line height |
| `--breakpoint-*` | `sm:`, `md:`, `lg:`, etc. |
| `--container-*` | `@sm:`, `@md:`, etc. |
| `--spacing-*` | `p-*`, `m-*`, `gap-*`, `w-*`, `h-*` |
| `--radius-*` | `rounded-*` |
| `--shadow-*` | `shadow-*` |
| `--inset-shadow-*` | `inset-shadow-*` |
| `--drop-shadow-*` | `drop-shadow-*` |
| `--blur-*` | `blur-*` |
| `--aspect-*` | `aspect-*` |
| `--ease-*` | `ease-*` |
| `--animate-*` | `animate-*` |

---

## 9. Adding Custom Styles

### Component Classes

```css
@layer components {
  .btn {
    padding: --spacing(2) --spacing(4);
    border-radius: var(--radius-lg);
    font-weight: var(--font-weight-semibold);
  }
  .btn-primary {
    background-color: var(--color-blue-500);
    color: var(--color-white);
    &:hover {
      background-color: var(--color-blue-600);
    }
  }
  .card {
    background-color: var(--color-white);
    border-radius: var(--radius-lg);
    padding: --spacing(6);
    box-shadow: var(--shadow-xl);
  }
}
```

```jsx
<button className="btn btn-primary">Save</button>
<div className="card rounded-none">{/* Override rounded */}</div>
```

### Base Styles

```css
@layer base {
  h1 { font-size: var(--text-2xl); font-weight: var(--font-weight-bold); }
  h2 { font-size: var(--text-xl); font-weight: var(--font-weight-semibold); }
  a { color: var(--color-blue-500); text-decoration: underline; }
}
```

### Using @apply

```css
.select2-dropdown {
  @apply rounded-b-lg shadow-md;
}
.select2-search {
  @apply rounded border border-gray-300;
}
```

### Using @variant in CSS

```css
.my-element {
  background: white;
  @variant dark {
    background: black;
  }
  @variant hover {
    background: gray;
  }
}
```

---

## 10. Custom Utilities (@utility)

### Simple Custom Utility

```css
@utility content-auto {
  content-visibility: auto;
}
```

```jsx
<div className="content-auto hover:content-auto">
```

### With Complex Selectors

```css
@utility scrollbar-hidden {
  &::-webkit-scrollbar {
    display: none;
  }
}
```

### Functional Utility (Accepts Values)

```css
@theme {
  --tab-size-2: 2;
  --tab-size-4: 4;
  --tab-size-8: 8;
}

@utility tab-* {
  tab-size: --value(--tab-size-*);       /* Theme values: tab-2, tab-4, tab-8 */
  tab-size: --value(integer);            /* Bare integers: tab-1, tab-76 */
  tab-size: --value([integer]);          /* Arbitrary: tab-[1], tab-[76] */
}
```

---

## 11. Custom Variants (@custom-variant)

```css
@custom-variant theme-midnight (&:where([data-theme="midnight"] *));
```

```jsx
<html data-theme="midnight">
  <button className="theme-midnight:bg-black theme-midnight:text-white">
    Midnight themed
  </button>
</html>
```

### Multi-Rule Variant

```css
@custom-variant any-hover {
  @media (any-hover: hover) {
    &:hover {
      @slot;
    }
  }
}
```

---

## 12. Functions & Directives

### All Directives

| Directive | Purpose |
|-----------|---------|
| `@import "tailwindcss"` | Import Tailwind CSS |
| `@theme { }` | Define design tokens |
| `@source "path"` | Explicitly register source files |
| `@utility name { }` | Create custom utility classes |
| `@variant name { }` | Apply variant inside CSS |
| `@custom-variant name` | Create custom variant |
| `@apply class1 class2` | Inline utilities in custom CSS |
| `@reference "path"` | Import for `@apply` without output |
| `@layer base/components` | Organize custom CSS into layers |
| `@config "path"` | Load v3 JS config (legacy) |
| `@plugin "path"` | Load v3 JS plugin (legacy) |

### Functions

```css
/* --alpha(): Adjust color opacity */
.element {
  color: --alpha(var(--color-lime-300) / 50%);
}

/* --spacing(): Generate spacing from theme */
.element {
  margin: --spacing(4);       /* = calc(var(--spacing) * 4) */
  padding: --spacing(2);
}

/* --value(): In @utility, match theme/bare/arbitrary values */
@utility tab-* {
  tab-size: --value(--tab-size-*, integer, [integer]);
}

/* --modifier(): In @utility, match modifiers after / */
@utility text-* {
  font-size: --value(--text-*, [length]);
  line-height: --modifier(--leading-*, [length], [*]);
}
```

---

## 13. Arbitrary Values

Use square brackets for one-off values outside your theme:

```jsx
// Colors
<div className="bg-[#316ff6]">
<div className="text-[rgb(255,115,0)]">
<div className="bg-[oklch(0.72_0.11_178)]">

// Spacing
<div className="top-[117px]">
<div className="p-[5%]">
<div className="m-[calc(100%-2rem)]">
<div className="max-h-[calc(100dvh-var(--spacing(6)))]">

// Grid
<div className="grid grid-cols-[24rem_2.5rem_minmax(0,1fr)]">

// CSS variables
<div className="bg-(--my-brand-color)">
<div className="text-(--heading-color)">

// CSS variables with type hints
<div className="text-(length:--my-var)">   // force length interpretation
<div className="text-(color:--my-var)">    // force color interpretation

// Arbitrary properties
<div className="[mask-type:luminance]">
<div className="[--scroll-offset:56px]">

// Arbitrary variants
<div className="[&>*]:p-4">               // all direct children
<div className="[&_p]:text-gray-600">     // all descendant paragraphs
<div className="lg:[&:nth-child(-n+3)]:hover:underline">

// Underscores for spaces
<div className="grid-cols-[1fr_500px_2fr]">
```

---

## 14. Class Detection & @source

### How Detection Works

Tailwind scans all source files as plain text looking for class name patterns. It does **not** parse JS/JSX/HTML.

### Critical Rule: No Dynamic Class Names

```jsx
// WRONG — Tailwind can't detect these
<div className={`bg-${color}-500`}>
<div className={`text-${error ? 'red' : 'green'}-600`}>

// CORRECT — Use complete static strings
<div className={color === 'blue' ? 'bg-blue-500' : 'bg-red-500'}>

// CORRECT — Map props to full class strings
const colorClasses = {
  blue: 'bg-blue-600 hover:bg-blue-500 text-white',
  red: 'bg-red-600 hover:bg-red-500 text-white',
  green: 'bg-green-600 hover:bg-green-500 text-white',
}
<div className={colorClasses[color]}>
```

### @source Directive

```css
@import "tailwindcss";

/* Add external library to scan */
@source "../node_modules/@acmecorp/ui-lib";

/* Set base path for monorepo */
@import "tailwindcss" source("../src");

/* Exclude paths */
@source not "../src/legacy";

/* Disable auto-detection */
@import "tailwindcss" source(none);
@source "../admin";
@source "../shared";

/* Safelist specific classes */
@source inline("underline");
@source inline("{hover:,focus:,}bg-red-{50,{100..900..100},950}");
```

---

## 15. Best Practices for React

### Component Patterns

```jsx
// Reusable component with variant props
function Button({ variant = 'primary', size = 'md', children, ...props }) {
  const variants = {
    primary: 'bg-blue-600 hover:bg-blue-700 text-white',
    secondary: 'bg-gray-200 hover:bg-gray-300 text-gray-800',
    danger: 'bg-red-600 hover:bg-red-700 text-white',
  }
  const sizes = {
    sm: 'px-3 py-1.5 text-sm',
    md: 'px-4 py-2 text-base',
    lg: 'px-6 py-3 text-lg',
  }
  return (
    <button
      className={`${variants[variant]} ${sizes[size]} rounded-lg font-medium transition-colors`}
      {...props}
    >
      {children}
    </button>
  )
}
```

### Conditional Classes with clsx

```bash
npm install clsx
```

```jsx
import clsx from 'clsx'

function Alert({ type, children }) {
  return (
    <div className={clsx(
      'rounded-lg p-4 text-sm',
      type === 'error' && 'bg-red-50 text-red-800 border border-red-200',
      type === 'success' && 'bg-green-50 text-green-800 border border-green-200',
      type === 'warning' && 'bg-yellow-50 text-yellow-800 border border-yellow-200',
    )}>
      {children}
    </div>
  )
}
```

### Recommended Tooling

1. **VS Code Extension** — `bradlc.vscode-tailwindcss` for autocomplete & hover previews
2. **Prettier Plugin** — `prettier-plugin-tailwindcss` for class sorting
3. **clsx** or **tailwind-merge** — for conditional & merging classes

### Common Layouts

```jsx
// Centered content
<div className="flex min-h-screen items-center justify-center">

// Sidebar layout
<div className="flex">
  <aside className="w-64 shrink-0">Sidebar</aside>
  <main className="flex-1">Content</main>
</div>

// Sticky header
<header className="sticky top-0 z-50 bg-white/80 backdrop-blur-sm">

// Card grid
<div className="grid grid-cols-1 gap-6 sm:grid-cols-2 lg:grid-cols-3">

// Full-bleed hero
<section className="relative h-[60vh] bg-cover bg-center">

// Fixed bottom bar (mobile)
<nav className="fixed bottom-0 left-0 right-0 border-t bg-white md:hidden">
```

---

## Quick Reference Links

- [Official Docs](https://tailwindcss.com/docs)
- [Utility Reference](https://tailwindcss.com/docs/styling-with-utility-classes)
- [Theme Configuration](https://tailwindcss.com/docs/theme)
- [Responsive Design](https://tailwindcss.com/docs/responsive-design)
- [Custom Styles](https://tailwindcss.com/docs/adding-custom-styles)
- [Functions & Directives](https://tailwindcss.com/docs/functions-and-directives)
- [Class Detection](https://tailwindcss.com/docs/detecting-classes-in-source-files)
- [v4 Upgrade Guide](https://tailwindcss.com/docs/upgrade-guide)
