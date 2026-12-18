
[![Video 1](/content/projects/img/long-term_video_synthesis/1.png)](https://player.vimeo.com/video/432363154?h=ea6088a397 "Video 1")
Video 1. Long-term video synthesis up to 500 frames by predicting the future frames through semantic segmentation maps.

Learning to synthesize the long-term future of videos is a stepping stone towards imitating human cognitive ability in temporal reasoning, planning, and decision making. However, it is known to be notoriously challenging due to complex spatiotemporal dynamics of pixels in high-dimensional space. As a result, existing algorithms often suffer from the collapse of semantics over time due to the catastrophic accumulation of prediction errors. To address such issues and achieve successful long-term video synthesis, we believe that utilizing low-dimensional space of abstract, structured representations for dynamics modeling is essential.

- **HVP** ([ICLR'21](https://arxiv.org/abs/2104.06697))
    
    In this work, we adopt semantic segmentation maps as the structured representations for dynamics modeling. Our method predicts future frames by first estimating a sequence of segmentation maps and subsequently translating the structures to pixels by video-to-video translation. Despite the simplicity, we show that modeling structures and their dynamics in the discrete semantic structure space with a stochastic recurrent estimator lead to surprisingly successful long-term prediction.  We evaluate our method on three challenging datasets involving car driving and human dancing, and demonstrate that it can generate complicated scene structures and motions over a very long time horizon (i.e., thousands of frames; see Video 1), setting a new standard of video prediction with orders of magnitude longer prediction time than existing approaches.

