Welcome to the Tutor LMS wiki!

LTI is mentioned in the H5P.org discussion forums as a way to integrate H5P into LMSs.

An old plugin can be downloaded from Sourceforge:
https://site.imsglobal.org/certifications/universitat-oberta-de-catalunya/lti-plugin-for-wordpress

Links:
- https://www.imsglobal.org/activity/learning-tools-interoperability (has a nice SVG image, shown below)
  - [LTI Advantage Implementation Guide](https://www.imsglobal.org/spec/lti/v1p3/impl/)
  - [LTI Migration Guide](https://www.imsglobal.org/spec/lti/v1p3/migr)
  - [LTI Advantage Conformance Certification Guide](https://www.imsglobal.org/spec/lti/v1p3/cert/)
    - [LTI Advantage Certification FAQ](https://www.imsglobal.org/lti-advantage-adoption)
- https://www.spvsoftwareproducts.com/php/wordpress-lti/
- http://www.celtic-project.org/
  - https://wordpress.org/plugins/lti-platform/
    > The LTI specifications from [1EdTech](https://www.imsglobal.org/activity/learning-tools-interoperability) provide a seamless and secure mechanism for making connections between a platform (such as an VLE/LMS) and a tool (such as a textbook on a publisher’s site or a quiz engine). This plugin enables WordPress to act as an LTI Platform and allow links to LTI tools to be embedded into pages within a site. (A [companion plugin](http://www.spvsoftwareproducts.com/php/wordpress-lti/) is also available which enables WordPress to act as an LTI tool.)
  - https://github.com/celtic-project/wordpress-lti
    - https://github.com/celtic-project/wordpress-lti/wiki
      - https://github.com/celtic-project/wordpress-lti/wiki/Installation
    - https://github.com/celtic-project/wordpress-lti-platform/wiki
      - https://github.com/celtic-project/wordpress-lti-platform/wiki/Administration
      - https://github.com/celtic-project/wordpress-lti-platform/wiki/Usage
        - ![https://github.com/celtic-project/wordpress-lti-platform/wiki/images/link1.png](https://github.com/celtic-project/wordpress-lti-platform/wiki/images/link1.png)
- https://github.com/OSCELOT/wordpress-lti


H5P integration could be done using LTI as a standard for embedding external tools into an LMS:

* https://docs.pedagoo.com/knowledgebase/lti-integration-wordpress/

  > LTI is an open standard created and maintained by the IMS Global Learning Consortium. LTI allows Administrators to add a special Web link inside a learning management system (LMS) such as Canvas, Blackboard, or Moodle that launches an external tool. This connection provides contextual information for the external tool including information about the User who selected the link, the course in which the link is posted, the specific exercise the link refers to, the User’s role in the course, and other useful data. LTI links make it easier for Instructors and Learners to use tools outside the learning management system environment and make them feel more “integrated” into the system.
  >
  > This document outlines how to set up the LTI integration between Pedagoo and your WordPress.
  >
  > How to set up the LTI integration between Pedagoo and your WordPress.
  >
  >  Download the following plugin: https://github.com/Saltbox/wordpress-lti-consumer
  >    Customize the page to your liking and enter the shortcode with the required and extra parameters:

The great idea here is that the shortcode parameters contain the additional information like the course, lesson and so on, so the H5P integration plugin has the needed info for:
- the plugin to mark a topic as completed
- the plugin to report quiz status for that Course's topic to enable this WordPress Plugin or Tutor LMS to display the quiz results 
for this particular H5P content type as being part of this Course/Topic:
  ```py
  [lti-launch consumer_key=Consumer key secret_key=Shared secret display=self action=button launch_url=Launch URL return_url=delivery.pedagoo.com resource_link_id=ID]
   ```

![https://www.imsglobal.org/sites/default/files/LTI%20Advantage%20UPDATED%20Graphic%20Sept%208%202020_0.svg](https://www.imsglobal.org/sites/default/files/LTI%20Advantage%20UPDATED%20Graphic%20Sept%208%202020_0.svg)