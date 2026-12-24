# Changelog
All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).

## [Unreleased]

- Pages CI pins `publish-pages.yml` to `aa8ecd7253c7c340559de77d47fa15196e7c3a74`.
- Apply plugin id `org.podval.tools.scala` 2.5.0.
- Pin org.podval.tools.scalajs 2.5.0.
- chore: dependency updates
- Plugin id `org.podval.tools.site-publisher` (`generateSite` / `serveSite`); Pages CI uses `./gradlew generateSite`.
- chore: Scala 3.9; Gradle setup aligned with site-publisher (`scalaVersion` property, `-release:25`, configuration
  cache).

## [] - 2026-08-
- switched to Podval site publisher;
- feat: favicon, license;
- correct handling of Hebrew;
- home page is the chunked book (not a directory listing);
- glossary: complete, clean up, restore transliterations to their originals;
- updates;

## [] - 2024-06-
- chore: switched from using Asciidoctor Gradle plugin to calling external asciidoctor (just as in the `opentorah`);
- chore: Gradle update;

## [] - 2023-04-09
- migrated from DocBook to Asciidoc;
- glossary;
- each Chumash is a part (and so is Glossary);
- Colophon moved to the front;
- directory structure simplifications;
- added license link to the HTML metadata;
- added Google Analytics tag;
- use shared CSS stylesheet instead of the embedded one.

## [] - 2019-01-30
- publishing 'docs' directory at www.chumashquestions.org;
- site repository deleted;
- switched to Gradle with DocBook plugin;
- LICENSE.md;
- CHANGELOG.md.

## [] - 2018-12-27
- typo correction from Zev Khazanovich.

## [] - 2017-10-29
- Gradle...

## [] - 2017-07-12
- typo corrections from Isaac Mushinsky (@imush);
- CSS cleanup.

## [] - 2017-06-30
- relicensed under cc by-nc-nd upon direct instructions from Nachmon Dov Wichnin;

## [] - 2017-01-08
- migrated from Hg to Git :(

## [] - 2016-04-26
- Avrohom Hillel Weissman sent in some stuff;
- added missing questions to parshas Pinchas, Shoftim, Mishpatim, Yisro, Vayikra;
- added questions for parshas Bereishis that were added to his copy of the book;
- added acknowledgment;

## [] - 2015-02-01
- publishing site repository at www.chumashquestions.org.

## [] - 2014-12-31
- split front- and back-matter;
- XSLT customization;
- Maven-standard layout and build;
- moved TODOs to GitHub issues;
- HTML stylesheet;
- README.md, Preface 2e, colophon and acknowledgments.

## [] - 2014-09-17
- holiday questions;
- front matter;
- started working on the Glossary.

## [] - 2014-08-22
- finished proofreading Chumash questions;
- moving on to the holidays etc.

## [] - 2014-27-07
- finished Bamidbar;
- started Devarim.

## [] - 2014-23-05
- Started on Bamidbar.

## [] - 2013-12-31
- proofreading;
- front matter;
- structure fine-tuning;
- customization layer;
- it is now possible to produce pdf for any chapter :)
- spell-checked Bereishis; started working on Shemos.

## [] - 2013-20-10
- initial check-in.
 