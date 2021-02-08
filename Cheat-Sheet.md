## Using nivio's proprietary YAML format

```yaml

    items:
    - identifier: blog-server
      name: Demo Blog
      type: webservice
      shortName: blog
      icon: https://s.w.org/style/images/about/WordPress-logotype-wmark.png
      version: 1.0
      software: Wordpress
      owner: Marketing
      description: Company blog
      team: alphateam
      contact: alphateam@acme.io
      links:
        homepage: https://acme.io
        repository: https://git.acme.io/blog-server
      group: content
      visibility: public
      tags:
      - CMS
      - UI
      networks:
      - content
      scale: 5
      hostType: docker
      note: to be replaced
      lifecycle: EOL
      statuses:
        - label: security
          status: red
          message: uses outdated version
      # relations to other services
      relations:
      - description: hourly push KPI data
        target: kpi-dashboard
        format: json
        type: dataflow
      # same as relations, but points to identifiers of items this one is dependend of
      providedBy:
      - wordpress-web
      - wordpress-mariadb
      - wordpress-redis

```