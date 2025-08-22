# Lila Plattform

In order to avoid spam and various other bots in their social media postings, german Twitch streamers have coined the term "lila Plattform" (lit. trans. _"purple platform"_) when talking about Twitch. Everyone knows what is meant, it is pretty obvious. 

Additionally, due to social media algorithms not wanting you to link stuff in the initial posting, we now have the combination of an obscured platform name with no direct links.

So, for shits and giggles I thought...why not have the obscured name as a redirect? **This is it.**

----

This project is purely a static page informing the users about the purpose of the two domains https://lila-plattform.tv and https://lila-plattform.de, there's no crazy backend logic whatsoever.

## Repository Rundown

### Technologies Used

- [Deno](https://deno.com/)
- [TypeScript](https://www.typescriptlang.org/)
- [Lume](https://lume.land/)
- [Tailwind CSS](https://tailwindcss.com/)

### Structure

- `_site`: Built version of the website.
- `config`: Contains an example webserver configuration to handle the redirects (with Caddy).
- `src`: Source code and assets of the website.

## Development

### Prerequisites

- Deno

### Running the Site locally

```shell
$ deno task serve
```

And the site will be accessible at `localhost:3000`.

### Building the Site locally

```shell
$ deno task build
```

And the site will be output in the `_site` directory.

## License

This website/project is licensed under the [WTFPL](./LICENSE).