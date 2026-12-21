# Babatunde Ogunlade public information website

Static-first, responsive multi-page public information website for biography, proposed priorities, dated news, press releases, announcements and an authorised photo gallery. News, press, announcement and gallery pages read their JSON feeds and hide drafts; the homepage shows the three most recent published news items.

The contact page does not collect messages until verified contact channels and a secure form endpoint are configured. Run `python tests/check_site.py` to validate the site structure. See `UPLOAD-GUIDE.md` for image uploads and CMS publishing.

The target domain is `https://babatundeogunlade.com`. A source commit does not itself confirm a successful Vercel deployment or DNS configuration.
