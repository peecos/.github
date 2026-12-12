# peecos umbrella and product websites

Owner direction, December 8, 2026: peecos.org is the main umbrella, while each main
public product/framework repository owns a dedicated GitHub Pages product site.
Agent VM Starter has the public nickname **Staff in a Box**; its repository name
and technical identity remain unchanged. Agent VM + PIOS Solo Liquid uses the
public nickname **Entourage in a Box**, retaining its technical repository identity.

The catalog lists six current public projects. Brand, media and community files
are shared supporting resources. Hosted or multi-tenant services must describe
their own actual operator and availability; a framework or website does not
create a service or a hosted account.

## The shared publication contract

- A product site explains purpose, fit, current status, first steps and related
  products, with visible source and technical documentation links.
- peecos.org remains the umbrella. The products link back to it and to one
  another; their publication does not depend on the umbrella deployment cycle.
- Use the canonical peecos/brand visual identity: white, ink, Fraunces/Inter/mono,
  generous editorial typography, hairline rules and a light theme.
- Keep the repository master at its existing source path. Where index.html is
  that master, the artifact publishes its exact bytes at master.html and the
  product landing at the root. Keep companion assets/links and legacy fragments
  accessible. Product text must not become a competing technical master.
- Product sites are static. Fonts/assets are served locally; main content and
  navigation work without JavaScript. There are no tracking scripts, logins,
  data collection or automatically invoked agent/model services.
- Each repository owns site/product.json, site/family.json, its template/assets
  and build/validation scripts. Update shared pattern copies deliberately; this
  catalog is discovery, not a runtime registry or automatic configuration feed.
- Pages uses the repository's main branch through a pinned custom Actions
  workflow. PR builds have no deployment authority. Main deployment uses the
  github-pages environment and only the required Pages/OIDC permissions.
- Verify actual live HTML, assets, canonical-master hashes, fragment navigation,
  phone/desktop layout and publication revision. A Git merge is not live proof.
- Keep blueprint, template, release, runtime acceptance and provider support
  separate. Runtime/image/data/agent authority is not granted by publication.

Product names and sites are in catalog.json. The same catalog is projected into
peecos-web for the Products directory. When names, URLs or maturity change,
refresh both discovery surfaces and the affected product's local content.

The initial sites use pattern version 1. Rebuild locally with python3 site/build.py
and validate with python3 site/check.py. Publication rollback is a source revert
and successful Pages deployment; retain the earlier commit and published revision.
The separate peecos.org Lovable Publish action remains its existing release path.

Code/styling: Apache-2.0. Explanatory documentation: CC BY 4.0,
Valto Loikkanen / peecos. Third-party fonts retain bundled licenses.

Staff in a Box composes portable Pals, skills, collaboration and execution. Agent VM Starter is its VM reference. Entourage adds PIOS, realized here with Solo Liquid. PAL identity, technical execution and scoped authority remain separate; see the product masters for implementation and maturity.
