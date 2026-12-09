# Fu Chen — Personal Website

A single-page academic website for [Fu Chen](https://dsdfasfaac.github.io/), adapted from [Academic Pages](https://github.com/academicpages/academicpages.github.io).

All public content is in `_pages/about.md`. The page layout and styling are in `_layouts/home.html` and `assets/css/home.css`. Previous section and publication URLs redirect to the homepage.

Publication thumbnails in `images/publications/` come from the corresponding [Zeva](https://air-embodied-brain.github.io/Zeva/), [Zeva-Ego](https://air-embodied-brain.github.io/Zeva-Ego/), and [Zetta](https://air-embodied-brain.github.io/zetta/) project pages.

The Zetta-RSR thumbnail is cropped from Figure 2 of [Zheng et al., Zetta-RSR (v2)](https://arxiv.org/abs/2611.41455v2), licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

Organization wordmarks in `images/organizations/` come from the user-provided [AIR](https://air.tsinghua.edu.cn/en/) image and the official sites of [EIT Ningbo](https://www.eitech.edu.cn/en/595/list.htm), [Gaoqing Electromechanical](https://www.hightorque.cn/), [USTC](https://www.ustc.edu.cn/), and [Hunan University](https://xb.hnu.edu.cn/).

The robot photograph in `images/engineering/` comes from the [HNU Yuelu RoboMaster team's basic_framework repository](https://github.com/HNUYueLuRM/basic_framework/blob/master/.assets/allrobot.jpg), where it is captioned as the robot lineup running the framework.

## Local preview

With Ruby and Bundler installed:

```sh
bundle install
bundle exec jekyll serve --config _config.yml,_config_dev.yml
```

Open <http://localhost:4000>.

## Attribution

Jekyll structure: [Academic Pages](https://github.com/academicpages/academicpages.github.io), MIT License. See [LICENSE](LICENSE).
