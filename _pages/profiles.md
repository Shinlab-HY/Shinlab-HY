---
layout: profiles
permalink: /people/
title: members
description: Members of the Shin Lab at Hanyang University.
nav: true
nav_order: 3

profiles:
  - align: right
    image: prof_pic.jpg
    content: about_pi.md
    image_circular: false
    more_info: >
      <p><strong>Sanghee Shin, Ph.D.</strong></p>
      <p>Assistant Professor</p>
     
  - align: left
    image: logo.jpeg
    content: you_are_next.md
    image_circular: false
    more_info: >
      <p><strong>You're Next!</strong></p>
      <p>Reserved for Our Next Member</p>
      <p><a href="mailto:Sanghee_shin@dfci.harvard.edu">Join Us</a></p>

  - align: right
    image: logo.jpeg
    content: join_the_lab.md
    image_circular: false
    more_info: >
      <p><strong>Future Grad Student / Postdoc</strong></p>
      <p>You can be here!</p>
      <p><a href="mailto:Sanghee_shin@dfci.harvard.edu">Contact PI</a></p>
---

<style>
  /* 1. 모든 프로필 이미지 크기 80px로 강제 고정 */
  .post article .profile img {
    width: 80px !important;
    max-width: 80px !important;
    min-width: 80px !important;
    height: auto !important;
  }

  /* 2. 이미지 컨테이너(float 영역) 자체의 너비도 줄여 글자와의 간격 맞춤 */
  .post article .profile {
    width: auto !important;
  }

  /* 3. 맨 마지막 항목(Join the Lab)을 아래 정중앙으로 배치 */
  .post article .profile:last-of-type {
    float: none !important;
    margin: 2.5rem auto 0 auto !important;
    text-align: center !important;
    display: block !important;
    width: 100% !important;
    max-width: 320px !important;
  }

  .post article .profile:last-of-type img {
    margin: 0 auto !important;
    display: block !important;
  }
</style>
