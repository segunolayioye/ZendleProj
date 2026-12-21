# Zendle

A campus food delivery interface built with Vue 3, Vue Router and Tailwind CSS. The prototype connects a landing page to a restaurant directory with sample delivery estimates.

[Try the live prototype](https://zendle-proj.vercel.app/)

## Explore the screens

1. Open the [landing page](src/views/Home.vue) at `/` and select **continue**.
2. On the [restaurant directory](src/views/Foods.vue) at `/foods`, look for the campus name, restaurant cards and delivery estimates.
3. Resize the directory to see the grid change from one column to four at the medium breakpoint.

School selection, sign-in and search are visual placeholders. The cards use sample data and the prototype does not place orders.

## Run locally

Use Node.js 24 and npm.

```sh
git clone https://github.com/segunolayioye/ZendleProj.git
cd ZendleProj
npm ci
npm run dev
```

Open the local URL that Vite prints. To check the production build, run `npm run build` followed by `npm run preview`.

[View the routes](src/router/index.js) · [See the original directory layout](https://github.com/segunolayioye/food_delivery)
