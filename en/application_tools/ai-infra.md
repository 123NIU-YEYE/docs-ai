<!--
 * Copyright 2022-2023 SPACEMIT. All rights reserved.
 * Use of this source code is governed by a BSD-style license
 * that can be found in the LICENSE file.
 * 
 * @Author: David(qiang.fu@spacemit.com)
 * @Date: 2026-05-13 09:46:09
 * @LastEditTime: 2026-12-18 15:11:56
 * @FilePath: \doc\docs-ai\zh\application_tools\index.md
 * @Description: 
-->
sidebar_position: 1

# AI Infra

This page summarizes the model test results from the December 15, 2026 AI Infra detailed test report. Test data was collected on K3 with Bianbu 4.0.9, covering two inference solutions: LLAMA and ONNX Runtime.

## Performance Data

The data covers 64 LLAMA models and 121 ONNX Runtime models each under 4-thread and 8-thread configurations, for a total of 306 model results. LLAMA tables list performance metrics such as thread count, input size, preprocessing and encoding time, prefill and generation throughput, server TTFT, token counts, frame rate, and real-time factor by model type; ONNX Runtime tables list data type, input shape, load time, inference time, and throughput. The metrics recorded vary by model task; refer to the table headers for their exact meaning and units.

Tables are grouped by model type as in the report, and sorted by model name within each group. A dash indicates that the detailed report did not provide a valid value for that item. Units for duration and throughput are shown in the table headers.

`Duration (s)` is the wall-clock time from when a task starts processing input until the complete output is generated, including the preprocessing, encoding, and inference or generation time actually performed by the task. The input/output definitions for each task type are as follows.

- LLM: Input sizes are shown as `pp1k` / `pp10k`, and generation sizes as `tg512@1k` / `tg512@10k`.
- VLM: Input is an image and a text prompt; output is generated text. `Resolution`, `vision_tokens`, `text_tokens`, and `output_tokens` describe the image dimensions, image tokens, prompt text tokens, and generated token count, respectively.
- ASR: Input is audio, output is recognized text. `Duration (s)` is measured from audio submission until the recognized text is fully returned. `Audio length (s)` is the input audio duration, and the token columns record the audio, text, and output token counts for the task.
- TTS: Input is the fixed text "今天天气不错，我们一起去公园散步吧。" ("The weather is nice today; let's go for a walk in the park.") and a reference voice WAV; output is a synthesized speech WAV. `Duration (s)` is the time from synthesis start to WAV completion; `audio_s` is the generated speech duration, `frames` is the number of generated frames, and `rtf` is duration divided by generated speech duration.
- Embed, Rerank, Intent, and VL Embed / VL Rerank: Input sizes are described by fields such as `pp512`, `vision_tokens`, and `text_tokens`.

For complete test details, see the LLAMA and ONNX Runtime detailed reports in the [AI Infra 2026-12-15 release package](https://archive.spacemit.com/spacemit-ai/ai-infra/ai-infra-20261215.tar.gz).

### LLAMA (64 models)

**LLM** · 32 models

<table>
  <thead>
    <tr>
<th>Model</th>
      <th>threads</th>
      <th>pp1k (t/s)</th>
      <th>tg512@1k (t/s)</th>
      <th>pp10k (t/s)</th>
      <th>tg512@10k (t/s)</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>deepseek-r1-distill-qwen-1.5b-q4_0</td>
      <td>8</td>
      <td>334.76</td>
      <td>20.46</td>
      <td>122.29</td>
      <td>10.18</td>
    </tr>
    <tr>
      <td>Gemma4-E2B-IT-Q4_0</td>
      <td>8</td>
      <td>106.17</td>
      <td>13.31</td>
      <td>48.55</td>
      <td>11.24</td>
    </tr>
    <tr>
      <td>glm-edge-1.5b-chat-q4_0</td>
      <td>8</td>
      <td>450.4</td>
      <td>22.13</td>
      <td>—</td>
      <td>—</td>
    </tr>
    <tr>
      <td>HY-MT1.5-1.8B-Q4_K_M</td>
      <td>8</td>
      <td>314.96</td>
      <td>15.71</td>
      <td>112.59</td>
      <td>8.89</td>
    </tr>
    <tr>
      <td>LFM2-24B-A2B-Q4_0</td>
      <td>8</td>
      <td>149.22</td>
      <td>15.19</td>
      <td>106.69</td>
      <td>11.97</td>
    </tr>
    <tr>
      <td>LFM2.5-1.2B-Instruct-Q4_0</td>
      <td>8</td>
      <td>656.69</td>
      <td>29.89</td>
      <td>305.99</td>
      <td>22.33</td>
    </tr>
    <tr>
      <td>LFM2.5-2.6B-Q4_0</td>
      <td>8</td>
      <td>300.95</td>
      <td>13.98</td>
      <td>177.57</td>
      <td>11.54</td>
    </tr>
    <tr>
      <td>LFM2.5-230M-Q4_0</td>
      <td>8</td>
      <td>2469.43</td>
      <td>111.74</td>
      <td>778.63</td>
      <td>56.46</td>
    </tr>
    <tr>
      <td>MiniCPM5-15B-A2.5B-Q4_K_M</td>
      <td>8</td>
      <td>104.16</td>
      <td>9.77</td>
      <td>49.23</td>
      <td>3.8</td>
    </tr>
    <tr>
      <td>MiniCPM5-1B-Q4_0</td>
      <td>8</td>
      <td>541.53</td>
      <td>33.72</td>
      <td>150.44</td>
      <td>19.35</td>
    </tr>
    <tr>
      <td>MiniCPM5-2B-Q4_0</td>
      <td>8</td>
      <td>304.13</td>
      <td>15.12</td>
      <td>88.46</td>
      <td>9.55</td>
    </tr>
    <tr>
      <td>qwen2.5-0.5b-instruct-q4_0</td>
      <td>8</td>
      <td>1133.7</td>
      <td>46.64</td>
      <td>222.91</td>
      <td>17.61</td>
    </tr>
    <tr>
      <td>qwen2.5-1.5b-instruct-q4_0</td>
      <td>8</td>
      <td>334.75</td>
      <td>20.51</td>
      <td>122.38</td>
      <td>10.18</td>
    </tr>
    <tr>
      <td>qwen2.5-3b-instruct-q4_0</td>
      <td>8</td>
      <td>249.97</td>
      <td>11.74</td>
      <td>92.28</td>
      <td>8.44</td>
    </tr>
    <tr>
      <td>qwen2.5-7b-instruct-q4_0</td>
      <td>8</td>
      <td>127.21</td>
      <td>5.49</td>
      <td>55.97</td>
      <td>4.01</td>
    </tr>
    <tr>
      <td>Qwen3-0.6B-Q4_0</td>
      <td>8</td>
      <td>1212.46</td>
      <td>34.64</td>
      <td>254.97</td>
      <td>13.01</td>
    </tr>
    <tr>
      <td>Qwen3-0.6B-Q4_1</td>
      <td>8</td>
      <td>708.28</td>
      <td>32.13</td>
      <td>157.28</td>
      <td>9.29</td>
    </tr>
    <tr>
      <td>Qwen3-0.6B-Q4_K_M</td>
      <td>8</td>
      <td>673.97</td>
      <td>31.02</td>
      <td>155.22</td>
      <td>9.03</td>
    </tr>
    <tr>
      <td>Qwen3-1.7B-Q8_0</td>
      <td>8</td>
      <td>249.87</td>
      <td>11.58</td>
      <td>111.71</td>
      <td>6.69</td>
    </tr>
    <tr>
      <td>Qwen3-30B-A3B-Instruct-2507-Q4_0</td>
      <td>8</td>
      <td>109.34</td>
      <td>10.1</td>
      <td>38.4</td>
      <td>5.43</td>
    </tr>
    <tr>
      <td>Qwen3-30B-A3B-Q4_0</td>
      <td>8</td>
      <td>112.19</td>
      <td>10.09</td>
      <td>38.55</td>
      <td>5.43</td>
    </tr>
    <tr>
      <td>Qwen3-4B-Q4_K_M</td>
      <td>8</td>
      <td>142.31</td>
      <td>7.43</td>
      <td>50.5</td>
      <td>4.18</td>
    </tr>
    <tr>
      <td>Qwen3-8B-Q4_0</td>
      <td>8</td>
      <td>117.66</td>
      <td>4.91</td>
      <td>46.41</td>
      <td>3.28</td>
    </tr>
    <tr>
      <td>Qwen3-8B-Q4_K_M</td>
      <td>8</td>
      <td>85.71</td>
      <td>4.24</td>
      <td>40.77</td>
      <td>2.95</td>
    </tr>
    <tr>
      <td>Qwen3.5-0.8B-Q4_0</td>
      <td>8</td>
      <td>1185.27</td>
      <td>35</td>
      <td>765.19</td>
      <td>28.3</td>
    </tr>
    <tr>
      <td>Qwen3.5-2B-Q4_0</td>
      <td>8</td>
      <td>663.48</td>
      <td>15.64</td>
      <td>528.49</td>
      <td>13.63</td>
    </tr>
    <tr>
      <td>Qwen3.5-35B-A3B-Q4_0</td>
      <td>8</td>
      <td>159.78</td>
      <td>7.49</td>
      <td>137.32</td>
      <td>5.42</td>
    </tr>
    <tr>
      <td>Qwen3.5-4B-Q4_0</td>
      <td>8</td>
      <td>260.95</td>
      <td>7.58</td>
      <td>205.15</td>
      <td>6.23</td>
    </tr>
    <tr>
      <td>Qwen3.6-35B-A3B-Q4_0</td>
      <td>8</td>
      <td>161.12</td>
      <td>9.04</td>
      <td>139.27</td>
      <td>6.16</td>
    </tr>
    <tr>
      <td>Qwen4-35B-A3B-Q4_0</td>
      <td>8</td>
      <td>87.68</td>
      <td>7.02</td>
      <td>54.51</td>
      <td>5.61</td>
    </tr>
    <tr>
      <td>SmallThinker-4B-A0.6B-Instruct.Q4_0</td>
      <td>8</td>
      <td>350.91</td>
      <td>22.11</td>
      <td>114.14</td>
      <td>9.23</td>
    </tr>
    <tr>
      <td>Spark-X2.6-4B-Q4_0</td>
      <td>8</td>
      <td>135.74</td>
      <td>8.06</td>
      <td>77.01</td>
      <td>6.8</td>
    </tr>
  </tbody>
</table>


**VLM** · 13 models

<table>
  <thead>
    <tr>
<th>Model</th>
<th>Duration (s)</th>
      <th>threads</th>
<th>Resolution</th>
      <th>preprocess_ms</th>
      <th>encoder_ms</th>
      <th>pp (t/s)</th>
      <th>tg (t/s)</th>
<th>Server TTFT (s)</th>
      <th>vision_tokens</th>
      <th>text_tokens</th>
      <th>output_tokens</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Gemma4-E2B-IT-Q4_0</td>
      <td>8.049</td>
      <td>8</td>
      <td>224×224</td>
      <td>31.06</td>
      <td>1111.23</td>
      <td>110.16</td>
      <td>13.59</td>
      <td>3.41</td>
      <td>225</td>
      <td>25</td>
      <td>64</td>
    </tr>
    <tr>
      <td>LFM2.5-VL-1.6B-Q4_0</td>
      <td>3.578</td>
      <td>8</td>
      <td>256×256</td>
      <td>34.31</td>
      <td>967.14</td>
      <td>523.96</td>
      <td>30.8</td>
      <td>1.53</td>
      <td>256</td>
      <td>22</td>
      <td>64</td>
    </tr>
    <tr>
      <td>LFM2.5-VL-450M-Q4_0</td>
      <td>1.223</td>
      <td>8</td>
      <td>256×256</td>
      <td>37.59</td>
      <td>281.89</td>
      <td>1486.72</td>
      <td>88.03</td>
      <td>0.51</td>
      <td>256</td>
      <td>22</td>
      <td>64</td>
    </tr>
    <tr>
      <td>MiniCPM-OCR-1.0-Q4_0</td>
      <td>2.669</td>
      <td>8</td>
      <td>448×448</td>
      <td>15.46</td>
      <td>939.06</td>
      <td>397.1</td>
      <td>79.11</td>
      <td>1.65</td>
      <td>252</td>
      <td>22</td>
      <td>82</td>
    </tr>
    <tr>
      <td>MiniCPM-V-4.6-Q4_1</td>
      <td>5.763</td>
      <td>8</td>
      <td>448×448</td>
      <td>97.48</td>
      <td>2434.82</td>
      <td>317.74</td>
      <td>29.64</td>
      <td>3.64</td>
      <td>320</td>
      <td>31</td>
      <td>64</td>
    </tr>
    <tr>
      <td>OvisOCR2-Q4_0</td>
      <td>2.441</td>
      <td>8</td>
      <td>768×768</td>
      <td>7.96</td>
      <td>89.98</td>
      <td>305.34</td>
      <td>41.22</td>
      <td>0.4</td>
      <td>76</td>
      <td>17</td>
      <td>85</td>
    </tr>
    <tr>
      <td>PaddleOCR-VL-1.6-Q4_K_M</td>
      <td>2.356</td>
      <td>8</td>
      <td>1001×1001</td>
      <td>11.78</td>
      <td>833.03</td>
      <td>829.65</td>
      <td>65.87</td>
      <td>1.07</td>
      <td>168</td>
      <td>15</td>
      <td>86</td>
    </tr>
    <tr>
      <td>Qwen3.5-0.8B-Q4_1</td>
      <td>4.01</td>
      <td>8</td>
      <td>768×768</td>
      <td>54.13</td>
      <td>745.31</td>
      <td>449.81</td>
      <td>30.12</td>
      <td>1.92</td>
      <td>484</td>
      <td>19</td>
      <td>64</td>
    </tr>
    <tr>
      <td>Qwen3.5-2B-Q4_1</td>
      <td>8.059</td>
      <td>8</td>
      <td>768×768</td>
      <td>50.88</td>
      <td>1944.48</td>
      <td>266.04</td>
      <td>15.1</td>
      <td>3.89</td>
      <td>484</td>
      <td>19</td>
      <td>64</td>
    </tr>
    <tr>
      <td>Qwen3.5-4B-Q4_1</td>
      <td>14.271</td>
      <td>8</td>
      <td>768×768</td>
      <td>50.19</td>
      <td>1945.58</td>
      <td>131.76</td>
      <td>7.45</td>
      <td>5.81</td>
      <td>484</td>
      <td>19</td>
      <td>64</td>
    </tr>
    <tr>
      <td>Qwen3.6-35B-A3B-Q4_0</td>
      <td>13.612</td>
      <td>8</td>
      <td>768×768</td>
      <td>50.59</td>
      <td>2806.6</td>
      <td>126.25</td>
      <td>9.31</td>
      <td>6.84</td>
      <td>484</td>
      <td>19</td>
      <td>64</td>
    </tr>
    <tr>
      <td>Qwen3VL-4B-Instruct-Q4_K_M</td>
      <td>14.013</td>
      <td>8</td>
      <td>768×768</td>
      <td>50.39</td>
      <td>2047.55</td>
      <td>124.37</td>
      <td>7.99</td>
      <td>6.13</td>
      <td>484</td>
      <td>17</td>
      <td>64</td>
    </tr>
    <tr>
      <td>SmolVLM-256M-Instruct-Q8_0</td>
      <td>0.859</td>
      <td>8</td>
      <td>512×512</td>
      <td>68.66</td>
      <td>275.01</td>
      <td>886.38</td>
      <td>51.27</td>
      <td>0.53</td>
      <td>128</td>
      <td>34</td>
      <td>18</td>
    </tr>
  </tbody>
</table>


**ASR** · 5 models

<table>
  <thead>
    <tr>
<th>Model</th>
<th>Duration (s)</th>
      <th>threads</th>
<th>Audio length (s)</th>
      <th>preprocess_ms</th>
      <th>encoder_ms</th>
      <th>pp (t/s)</th>
      <th>tg (t/s)</th>
<th>Server TTFT (s)</th>
      <th>audio_tokens</th>
      <th>text_tokens</th>
      <th>output_tokens</th>
      <th>rtf</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Fun-ASR-Nano-2512-Q4_K_M</td>
      <td>0.404</td>
      <td>8</td>
      <td>2.32</td>
      <td>7.6</td>
      <td>89.2</td>
      <td>367.11</td>
      <td>43.76</td>
      <td>0.24</td>
      <td>39</td>
      <td>15</td>
      <td>8</td>
      <td>0.174</td>
    </tr>
    <tr>
      <td>Gemma4-ASR-E2B-Q4_0</td>
      <td>0.866</td>
      <td>8</td>
      <td>2.32</td>
      <td>1.39</td>
      <td>187.53</td>
      <td>293.16</td>
      <td>16.75</td>
      <td>0.45</td>
      <td>58</td>
      <td>18</td>
      <td>8</td>
      <td>0.373</td>
    </tr>
    <tr>
      <td>Qwen3-ASR-0.6B-Q4_0-IMAT</td>
      <td>0.388</td>
      <td>8</td>
      <td>2.32</td>
      <td>1.42</td>
      <td>63.84</td>
      <td>435.33</td>
      <td>51.19</td>
      <td>0.17</td>
      <td>30</td>
      <td>17</td>
      <td>12</td>
      <td>0.167</td>
    </tr>
    <tr>
      <td>Qwen3-ASR-0.6B-Q8_0</td>
      <td>0.508</td>
      <td>8</td>
      <td>2.32</td>
      <td>1.56</td>
      <td>62.16</td>
      <td>356.68</td>
      <td>35.27</td>
      <td>0.2</td>
      <td>30</td>
      <td>17</td>
      <td>12</td>
      <td>0.218</td>
    </tr>
    <tr>
      <td>Qwen3-ASR-1.7B-Q8_0</td>
      <td>1.087</td>
      <td>8</td>
      <td>2.32</td>
      <td>1.54</td>
      <td>81.97</td>
      <td>150.57</td>
      <td>13.02</td>
      <td>0.4</td>
      <td>30</td>
      <td>17</td>
      <td>10</td>
      <td>0.468</td>
    </tr>
  </tbody>
</table>


**TTS** · 2 models

<table>
  <thead>
    <tr>
<th>Model</th>
<th>Duration (s)</th>
      <th>threads</th>
      <th>fps (frames/s)</th>
      <th>rtf</th>
      <th>audio_s (s)</th>
      <th>frames</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Fun-CosyVoice3-0.5B-2512</td>
      <td>2.476</td>
      <td>4</td>
      <td>31.5</td>
      <td>0.794</td>
      <td>3.12</td>
      <td>78</td>
    </tr>
    <tr>
      <td>Qwen3-TTS-12Hz-0.6B-Base</td>
      <td>2.64</td>
      <td>4</td>
      <td>17.78</td>
      <td>0.825</td>
      <td>3.2</td>
      <td>40</td>
    </tr>
  </tbody>
</table>


**Embed** · 7 models

<table>
  <thead>
    <tr>
<th>Model</th>
      <th>threads</th>
      <th>pp512 (t/s)</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Bge-Small-En-V1.5-Q4_K_M</td>
      <td>8</td>
      <td>8873.09</td>
    </tr>
    <tr>
      <td>Bge-Small-Zh-V1.5-Q4_K_M</td>
      <td>8</td>
      <td>27971.32</td>
    </tr>
    <tr>
      <td>Jina-Embeddings-V5-Text-Small-Retrieval-Q4_K_M</td>
      <td>8</td>
      <td>1728.41</td>
    </tr>
    <tr>
      <td>Nomic-Embed-Text-V2-Moe-Q4_0</td>
      <td>8</td>
      <td>3885.78</td>
    </tr>
    <tr>
      <td>piccolo-large-zh-v2-q4_0</td>
      <td>8</td>
      <td>1487.64</td>
    </tr>
    <tr>
      <td>Qwen3-Embedding-0.6B-Q4_0</td>
      <td>8</td>
      <td>1639.62</td>
    </tr>
    <tr>
      <td>Qwen3-Embedding-0.6B-Q8_0</td>
      <td>8</td>
      <td>1742.5</td>
    </tr>
  </tbody>
</table>


**Rerank** · 2 models

<table>
  <thead>
    <tr>
<th>Model</th>
      <th>threads</th>
      <th>pp512 (t/s)</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Bge-Reranker-V2-M3-Q4_0</td>
      <td>8</td>
      <td>1493.25</td>
    </tr>
    <tr>
      <td>Qwen3-Reranker-0.6B-Q4_0</td>
      <td>8</td>
      <td>1650.09</td>
    </tr>
  </tbody>
</table>


**Intent** · 1 model

<table>
  <thead>
    <tr>
<th>Model</th>
      <th>threads</th>
      <th>pp512 (t/s)</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Kev-0.8B-Q8_0</td>
      <td>8</td>
      <td>407.03</td>
    </tr>
  </tbody>
</table>


**VL Embed** · 1 model

<table>
  <thead>
    <tr>
<th>Model</th>
<th>Duration (s)</th>
      <th>threads</th>
      <th>pp (t/s)</th>
      <th>preprocess_ms</th>
      <th>encoder_ms</th>
      <th>vision_tokens</th>
      <th>text_tokens</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Qwen3-VL-Embedding-2B-Q4_0</td>
      <td>1.557</td>
      <td>8</td>
      <td>445.38</td>
      <td>58.07</td>
      <td>890.65</td>
      <td>256</td>
      <td>3</td>
    </tr>
  </tbody>
</table>


**VL Rerank** · 1 model

<table>
  <thead>
    <tr>
<th>Model</th>
<th>Duration (s)</th>
      <th>threads</th>
      <th>pp (t/s)</th>
      <th>preprocess_ms</th>
      <th>encoder_ms</th>
      <th>vision_tokens</th>
      <th>text_tokens</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Qwen3-VL-Reranker-2B-Q4_0</td>
      <td>2.419</td>
      <td>8</td>
      <td>420.1</td>
      <td>60.87</td>
      <td>894.39</td>
      <td>256</td>
      <td>349</td>
    </tr>
  </tbody>
</table>


### ONNX Runtime · 4 Threads

121 models in total.

**Vision** · 109 models

<table>
  <thead>
    <tr>
<th>Model</th>
<th>Data type</th>
<th>Input shape</th>
<th>Load (ms)</th>
<th>Inference (ms)</th>
<th>Throughput</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>2d106det</td>
      <td>FP32</td>
      <td>1×3×192×192</td>
      <td>78.5</td>
      <td>6.6113</td>
      <td>151.26 FPS</td>
    </tr>
    <tr>
      <td>adaface_ir101_webface12m_merged.dynq</td>
<td>INT8 dynamic</td>
      <td>1×3×112×112</td>
      <td>289.1</td>
      <td>120.846</td>
      <td>8.27 FPS</td>
    </tr>
    <tr>
      <td>arcface_mobilefacenet_cut.q</td>
<td>INT8 static</td>
      <td>1×3×112×112</td>
      <td>270.9</td>
      <td>2.8981</td>
      <td>345.05 FPS</td>
    </tr>
    <tr>
      <td>avtrack_deit_depth4.q</td>
<td>INT8 static</td>
      <td>1×3×128×128 (2 items)</td>
      <td>308.8</td>
      <td>6.7838</td>
      <td>147.41 ops/s</td>
    </tr>
    <tr>
      <td>avtrack_deit_depth6.q</td>
<td>INT8 static</td>
      <td>1×3×128×128 (2 items)</td>
      <td>400.8</td>
      <td>9.4974</td>
      <td>105.29 ops/s</td>
    </tr>
    <tr>
      <td>BANet 2D Small</td>
<td>INT8 static</td>
      <td>2×3×512×640</td>
      <td>2510.2</td>
      <td>118.6215</td>
      <td>8.43 pairs/s</td>
    </tr>
    <tr>
      <td>clip_text</td>
      <td>FP32</td>
      <td>4×77</td>
      <td>1767.9</td>
      <td>248.2538</td>
      <td>4.03 ops/s</td>
    </tr>
    <tr>
      <td>cosplace_resnet50_512.q</td>
<td>INT8 static</td>
      <td>1×3×512×512</td>
      <td>517.9</td>
      <td>32.1918</td>
      <td>31.06 FPS</td>
    </tr>
    <tr>
      <td>deimv2m.fp16</td>
      <td>FP16</td>
      <td>1×3×640×640 (2 items)</td>
      <td>1368.5</td>
      <td>252.466</td>
      <td>3.96 FPS</td>
    </tr>
    <tr>
      <td>deimv2n.fp16</td>
      <td>FP16</td>
      <td>1×3×640×640 (2 items)</td>
      <td>574.5</td>
      <td>38.839</td>
      <td>25.75 FPS</td>
    </tr>
    <tr>
      <td>deimv2s.fp16</td>
      <td>FP16</td>
      <td>1×3×640×640 (2 items)</td>
      <td>1306.4</td>
      <td>188.5717</td>
      <td>5.30 FPS</td>
    </tr>
    <tr>
      <td>det_10g.q</td>
<td>INT8 static</td>
      <td>1×3×640×640</td>
      <td>512.9</td>
      <td>28.0543</td>
      <td>35.65 FPS</td>
    </tr>
    <tr>
      <td>det_10g_fixed.q</td>
<td>INT8 static</td>
      <td>1×3×640×640</td>
      <td>273.0</td>
      <td>20.3107</td>
      <td>49.24 FPS</td>
    </tr>
    <tr>
      <td>efficientnet_v1_b0.fp16</td>
      <td>FP16</td>
      <td>1×3×224×224</td>
      <td>111.8</td>
      <td>11.8797</td>
      <td>84.18 FPS</td>
    </tr>
    <tr>
      <td>efficientnet_v1_b0.q</td>
<td>INT8 static</td>
      <td>1×3×224×224</td>
      <td>585.2</td>
      <td>9.0387</td>
      <td>110.64 FPS</td>
    </tr>
    <tr>
      <td>efficientnet_v1_b1.fp16</td>
      <td>FP16</td>
      <td>1×3×224×224</td>
      <td>148.5</td>
      <td>17.1817</td>
      <td>58.20 FPS</td>
    </tr>
    <tr>
      <td>efficientnet_v1_b1.q</td>
<td>INT8 static</td>
      <td>1×3×224×224</td>
      <td>794.6</td>
      <td>13.6034</td>
      <td>73.51 FPS</td>
    </tr>
    <tr>
      <td>efficientnet_v2_s.fp16</td>
      <td>FP16</td>
      <td>1×3×224×224</td>
      <td>238.8</td>
      <td>25.9584</td>
      <td>38.52 FPS</td>
    </tr>
    <tr>
      <td>efficientnet_v2_s.q</td>
<td>INT8 static</td>
      <td>1×3×224×224</td>
      <td>1409.2</td>
      <td>12.4675</td>
      <td>80.21 FPS</td>
    </tr>
    <tr>
      <td>emotion_lstm_affwild2_final.q</td>
<td>INT8 static</td>
      <td>1×10×512</td>
      <td>40.8</td>
      <td>9.2577</td>
      <td>108.02 ops/s</td>
    </tr>
    <tr>
      <td>emotion_resnet50_features.dynq</td>
<td>INT8 dynamic</td>
      <td>1×3×224×224</td>
      <td>118.3</td>
      <td>58.667</td>
      <td>17.05 FPS</td>
    </tr>
    <tr>
      <td>emotion_resnet50_final.q</td>
<td>INT8 static</td>
      <td>1×3×224×224</td>
      <td>263.2</td>
      <td>7.2232</td>
      <td>138.44 FPS</td>
    </tr>
    <tr>
      <td>genderage.q</td>
<td>INT8 static</td>
      <td>1×3×96×96</td>
      <td>128.9</td>
      <td>0.5315</td>
      <td>1881.47 FPS</td>
    </tr>
    <tr>
      <td>image_encoder.fp16</td>
      <td>FP16</td>
      <td>1×3×256×256</td>
      <td>604.1</td>
      <td>71.7231</td>
      <td>13.94 FPS</td>
    </tr>
    <tr>
      <td>lightglue_for_superpoint_512_depth1.fp16</td>
      <td>FP16</td>
      <td>2×512×2 (2 items)</td>
      <td>—</td>
      <td>—</td>
      <td>—</td>
    </tr>
    <tr>
      <td>lightglue_for_superpoint_512_depth9.fp16</td>
      <td>FP16</td>
      <td>2×512×2 (2 items)</td>
      <td>—</td>
      <td>—</td>
      <td>—</td>
    </tr>
    <tr>
      <td>mixformer_v2.q</td>
<td>INT8 static</td>
      <td>1×3×112×112 (3 items)</td>
      <td>427.0</td>
      <td>19.1442</td>
      <td>52.24 ops/s</td>
    </tr>
    <tr>
      <td>mobileclip.q</td>
<td>INT8 static</td>
      <td>1×77</td>
      <td>840.9</td>
      <td>23.6917</td>
      <td>42.21 ops/s</td>
    </tr>
    <tr>
      <td>mobilenet_v1.q</td>
<td>INT8 static</td>
      <td>1×3×224×224</td>
      <td>138.9</td>
      <td>2.0965</td>
      <td>476.99 FPS</td>
    </tr>
    <tr>
      <td>mobilenet_v2.q</td>
<td>INT8 static</td>
      <td>1×3×224×224</td>
      <td>225.5</td>
      <td>2.3553</td>
      <td>424.57 FPS</td>
    </tr>
    <tr>
      <td>mobilenet_v3_large.fp16</td>
      <td>FP16</td>
      <td>1×3×224×224</td>
      <td>93.5</td>
      <td>5.7967</td>
      <td>172.51 FPS</td>
    </tr>
    <tr>
      <td>mobilenet_v3_small.fp16</td>
      <td>FP16</td>
      <td>1×3×224×224</td>
      <td>80.4</td>
      <td>3.0801</td>
      <td>324.66 FPS</td>
    </tr>
    <tr>
      <td>mobilesam_decoder_sim.dynq</td>
<td>INT8 dynamic</td>
      <td>1×256×28×28 (5 items)</td>
      <td>316.3</td>
      <td>18.6684</td>
      <td>53.57 ops/s</td>
    </tr>
    <tr>
      <td>mobilesam_encoder_tiny_sim.fp16</td>
      <td>FP16</td>
      <td>1×3×448×448</td>
      <td>160.4</td>
      <td>60.0042</td>
      <td>16.67 FPS</td>
    </tr>
    <tr>
      <td>mobileseg_mobilenetv2_cityscapes_1024x512.q</td>
<td>INT8 static</td>
      <td>1×3×512×1024</td>
      <td>627.3</td>
      <td>26.8974</td>
      <td>37.18 FPS</td>
    </tr>
    <tr>
      <td>nanotrack_backbone1</td>
      <td>FP32</td>
      <td>1×3×127×127</td>
      <td>60.5</td>
      <td>2.9118</td>
      <td>343.43 FPS</td>
    </tr>
    <tr>
      <td>nanotrack_backbone2.q</td>
<td>INT8 static</td>
      <td>1×3×255×255</td>
      <td>126.1</td>
      <td>2.3099</td>
      <td>432.92 FPS</td>
    </tr>
    <tr>
      <td>nanotrack_head.q</td>
<td>INT8 static</td>
      <td>1×96×8×8 (2 items)</td>
      <td>125.8</td>
      <td>0.4176</td>
      <td>2394.64 ops/s</td>
    </tr>
    <tr>
      <td>ocsort_yoloxs_sim.fp32</td>
      <td>FP32</td>
      <td>1×3×608×1088</td>
      <td>156.8</td>
      <td>497.6131</td>
      <td>2.01 FPS</td>
    </tr>
    <tr>
      <td>PP-OCRv6_small_det_640x640.fp16</td>
      <td>FP16</td>
      <td>1×3×640×640</td>
      <td>93.1</td>
      <td>65.496</td>
      <td>15.27 FPS</td>
    </tr>
    <tr>
      <td>PP-OCRv6_small_rec_48x320.dynq</td>
<td>INT8 dynamic</td>
      <td>1×3×48×320</td>
      <td>119.2</td>
      <td>16.2277</td>
      <td>61.62 FPS</td>
    </tr>
    <tr>
      <td>PP-OCRv6_tiny_det_640x640.fp16</td>
      <td>FP16</td>
      <td>1×3×640×640</td>
      <td>83.9</td>
      <td>33.5612</td>
      <td>29.80 FPS</td>
    </tr>
    <tr>
      <td>PP-OCRv6_tiny_rec_48x320.dynq</td>
<td>INT8 dynamic</td>
      <td>1×3×48×320</td>
      <td>64.8</td>
      <td>4.3594</td>
      <td>229.39 FPS</td>
    </tr>
    <tr>
      <td>pp_liteseg.q</td>
<td>INT8 static</td>
      <td>1×3×512×1024</td>
      <td>719.8</td>
      <td>154.4309</td>
      <td>6.48 FPS</td>
    </tr>
    <tr>
      <td>resnet18.q</td>
<td>INT8 static</td>
      <td>1×3×224×224</td>
      <td>107.6</td>
      <td>3.0017</td>
      <td>333.14 FPS</td>
    </tr>
    <tr>
      <td>resnet50.b4.q</td>
<td>INT8 static</td>
      <td>4×3×224×224</td>
      <td>210.6</td>
      <td>23.1689</td>
      <td>172.65 images/s</td>
    </tr>
    <tr>
      <td>resnet50.fp16</td>
      <td>FP16</td>
      <td>1×3×224×224</td>
      <td>150.3</td>
      <td>14.794</td>
      <td>67.59 FPS</td>
    </tr>
    <tr>
      <td>resnet50.q</td>
<td>INT8 static</td>
      <td>1×3×224×224</td>
      <td>258.9</td>
      <td>7.3513</td>
      <td>136.03 FPS</td>
    </tr>
    <tr>
      <td>rfdetr-medium.fp16</td>
      <td>FP16</td>
      <td>1×3×576×576</td>
      <td>777.2</td>
      <td>133.3807</td>
      <td>7.50 FPS</td>
    </tr>
    <tr>
      <td>rfdetr-nano.fp16</td>
      <td>FP16</td>
      <td>1×3×384×384</td>
      <td>657.7</td>
      <td>48.8772</td>
      <td>20.46 FPS</td>
    </tr>
    <tr>
      <td>rfdetr-small.fp16</td>
      <td>FP16</td>
      <td>1×3×512×512</td>
      <td>715.3</td>
      <td>86.7667</td>
      <td>11.53 FPS</td>
    </tr>
    <tr>
      <td>rtdetr_r18.fp16</td>
      <td>FP16</td>
      <td>1×3×640×640 (2 items)</td>
      <td>531.9</td>
      <td>78.8675</td>
      <td>12.68 FPS</td>
    </tr>
    <tr>
      <td>rtdetrv2_s.fp16</td>
      <td>FP16</td>
      <td>1×3×640×640 (2 items)</td>
      <td>513.6</td>
      <td>79.3641</td>
      <td>12.60 FPS</td>
    </tr>
    <tr>
      <td>rtmpose_m.fp16</td>
      <td>FP16</td>
      <td>1×3×256×192</td>
      <td>246.7</td>
      <td>12.3374</td>
      <td>81.05 FPS</td>
    </tr>
    <tr>
      <td>rtmpose_s.fp16</td>
      <td>FP16</td>
      <td>1×3×256×192</td>
      <td>164.4</td>
      <td>7.086</td>
      <td>141.12 FPS</td>
    </tr>
    <tr>
      <td>siglip2_text_encoder.dynq</td>
<td>INT8 dynamic</td>
      <td>1×64</td>
      <td>4660.3</td>
      <td>38.4899</td>
      <td>25.98 ops/s</td>
    </tr>
    <tr>
      <td>siglip2_vision_encoder_fp16_proj.dynq</td>
<td>INT8 dynamic</td>
      <td>1×3×224×224</td>
      <td>990.2</td>
      <td>69.8554</td>
      <td>14.32 FPS</td>
    </tr>
    <tr>
      <td>stgcn.dynq</td>
<td>INT8 dynamic</td>
      <td>1×3×30×14 (2 items)</td>
      <td>207.4</td>
      <td>55.22</td>
      <td>18.11 ops/s</td>
    </tr>
    <tr>
      <td>stgcn.fp32</td>
      <td>FP32</td>
      <td>1×3×30×14 (2 items)</td>
      <td>210.5</td>
      <td>374.9583</td>
      <td>2.67 ops/s</td>
    </tr>
    <tr>
      <td>superpoint_512x512_top512_batch1</td>
      <td>FP32</td>
      <td>1×1×512×512</td>
      <td>70.0</td>
      <td>553.7266</td>
      <td>1.81 FPS</td>
    </tr>
    <tr>
      <td>superpoint_512x512_top512_batch1.q</td>
<td>INT8 static</td>
      <td>1×1×512×512</td>
      <td>116.0</td>
      <td>35.337</td>
      <td>28.30 FPS</td>
    </tr>
    <tr>
      <td>text_encoder</td>
      <td>FP32</td>
      <td>1×77</td>
      <td>2187.4</td>
      <td>157.7542</td>
      <td>6.34 ops/s</td>
    </tr>
    <tr>
      <td>vit_b_16.fp16</td>
      <td>FP16</td>
      <td>1×3×224×224</td>
      <td>390.7</td>
      <td>46.1521</td>
      <td>21.67 FPS</td>
    </tr>
    <tr>
      <td>vit_b_16.q</td>
<td>INT8 static</td>
      <td>1×3×224×224</td>
      <td>617.4</td>
      <td>33.8725</td>
      <td>29.52 FPS</td>
    </tr>
    <tr>
      <td>w600k_r50.q</td>
<td>INT8 static</td>
      <td>1×3×112×112</td>
      <td>468.3</td>
      <td>16.0292</td>
      <td>62.39 FPS</td>
    </tr>
    <tr>
      <td>yolo11m.q</td>
<td>INT8 static</td>
      <td>1×3×640×640</td>
      <td>1123.0</td>
      <td>61.0085</td>
      <td>16.39 FPS</td>
    </tr>
    <tr>
      <td>yolo11n.q</td>
<td>INT8 static</td>
      <td>1×3×640×640</td>
      <td>780.6</td>
      <td>15.6459</td>
      <td>63.91 FPS</td>
    </tr>
    <tr>
      <td>yolo11s.q</td>
<td>INT8 static</td>
      <td>1×3×640×640</td>
      <td>796.0</td>
      <td>26.944</td>
      <td>37.11 FPS</td>
    </tr>
    <tr>
      <td>yolo12m.q</td>
<td>INT8 static</td>
      <td>1×3×640×640</td>
      <td>1530.8</td>
      <td>107.9036</td>
      <td>9.27 FPS</td>
    </tr>
    <tr>
      <td>yolo12n.q</td>
<td>INT8 static</td>
      <td>1×3×640×640</td>
      <td>1353.5</td>
      <td>31.8668</td>
      <td>31.38 FPS</td>
    </tr>
    <tr>
      <td>yolo12s.q</td>
<td>INT8 static</td>
      <td>1×3×640×640</td>
      <td>1365.4</td>
      <td>56.4434</td>
      <td>17.72 FPS</td>
    </tr>
    <tr>
      <td>yolo26m-depth.fp16</td>
      <td>FP16</td>
      <td>1×3×768×768</td>
      <td>362.1</td>
      <td>149.9383</td>
      <td>6.67 FPS</td>
    </tr>
    <tr>
      <td>yolo26m-seg.fp16</td>
      <td>FP16</td>
      <td>1×3×640×640</td>
      <td>432.5</td>
      <td>135.6237</td>
      <td>7.37 FPS</td>
    </tr>
    <tr>
      <td>yolo26m-sem.fp16</td>
      <td>FP16</td>
      <td>1×3×512×1024</td>
      <td>139.1</td>
      <td>122.4969</td>
      <td>8.16 FPS</td>
    </tr>
    <tr>
      <td>yolo26m.q</td>
<td>INT8 static</td>
      <td>1×3×640×640</td>
      <td>2209.8</td>
      <td>72.0573</td>
      <td>13.88 FPS</td>
    </tr>
    <tr>
      <td>yolo26n-depth.fp16</td>
      <td>FP16</td>
      <td>1×3×768×768</td>
      <td>253.9</td>
      <td>56.2354</td>
      <td>17.78 FPS</td>
    </tr>
    <tr>
      <td>yolo26n-seg.fp16</td>
      <td>FP16</td>
      <td>1×3×640×640</td>
      <td>305.0</td>
      <td>27.4208</td>
      <td>36.47 FPS</td>
    </tr>
    <tr>
      <td>yolo26n-sem.fp16</td>
      <td>FP16</td>
      <td>1×3×512×1024</td>
      <td>93.4</td>
      <td>46.2331</td>
      <td>21.63 FPS</td>
    </tr>
    <tr>
      <td>yolo26n.q</td>
<td>INT8 static</td>
      <td>1×3×640×640</td>
      <td>1843.9</td>
      <td>20.9367</td>
      <td>47.76 FPS</td>
    </tr>
    <tr>
      <td>yolo26s-depth.fp16</td>
      <td>FP16</td>
      <td>1×3×768×768</td>
      <td>290.1</td>
      <td>82.2036</td>
      <td>12.16 FPS</td>
    </tr>
    <tr>
      <td>yolo26s-seg.fp16</td>
      <td>FP16</td>
      <td>1×3×640×640</td>
      <td>341.3</td>
      <td>54.5761</td>
      <td>18.32 FPS</td>
    </tr>
    <tr>
      <td>yolo26s-sem.fp16</td>
      <td>FP16</td>
      <td>1×3×512×1024</td>
      <td>107.4</td>
      <td>65.0104</td>
      <td>15.38 FPS</td>
    </tr>
    <tr>
      <td>yolo26s.q</td>
<td>INT8 static</td>
      <td>1×3×640×640</td>
      <td>1925.9</td>
      <td>34.2574</td>
      <td>29.19 FPS</td>
    </tr>
    <tr>
      <td>yoloe-v8s-seg.dynq</td>
<td>INT8 dynamic</td>
      <td>1×3×640×640 (2 items)</td>
      <td>267.6</td>
      <td>606.6079</td>
      <td>1.65 FPS</td>
    </tr>
    <tr>
      <td>yoloe26n_text_sim.fp16</td>
      <td>FP16</td>
      <td>1×77</td>
      <td>697.1</td>
      <td>15.3364</td>
      <td>65.20 ops/s</td>
    </tr>
    <tr>
      <td>yoloe26n_vp_det_sim.fp16</td>
      <td>FP16</td>
      <td>1×3×640×640 (2 items)</td>
      <td>159.1</td>
      <td>27.5506</td>
      <td>36.30 FPS</td>
    </tr>
    <tr>
      <td>yoloe26n_vpe_sim.fp16</td>
      <td>FP16</td>
      <td>—</td>
      <td>—</td>
      <td>—</td>
      <td>—</td>
    </tr>
    <tr>
      <td>yolop-288-512-sim.q</td>
<td>INT8 static</td>
      <td>1×3×288×512</td>
      <td>1176.2</td>
      <td>67.7056</td>
      <td>14.77 FPS</td>
    </tr>
    <tr>
      <td>yolopv2_288x512_sim.q</td>
<td>INT8 static</td>
      <td>1×3×288×512</td>
      <td>1317.6</td>
      <td>63.1532</td>
      <td>15.83 FPS</td>
    </tr>
    <tr>
      <td>yolov5_gesture.q</td>
<td>INT8 static</td>
      <td>1×3×640×640</td>
      <td>410.9</td>
      <td>20.6009</td>
      <td>48.54 FPS</td>
    </tr>
    <tr>
      <td>yolov5n-face_cut.q</td>
<td>INT8 static</td>
      <td>1×3×640×640</td>
      <td>781.5</td>
      <td>23.0719</td>
      <td>43.34 FPS</td>
    </tr>
    <tr>
      <td>yolov5n.q</td>
<td>INT8 static</td>
      <td>1×3×640×640</td>
      <td>626.3</td>
      <td>14.5653</td>
      <td>68.66 FPS</td>
    </tr>
    <tr>
      <td>yolov5s.q</td>
<td>INT8 static</td>
      <td>1×3×640×640</td>
      <td>636.7</td>
      <td>24.2083</td>
      <td>41.31 FPS</td>
    </tr>
    <tr>
      <td>yolov8_fire.q</td>
<td>INT8 static</td>
      <td>1×3×640×640</td>
      <td>506.6</td>
      <td>24.1966</td>
      <td>41.33 FPS</td>
    </tr>
    <tr>
      <td>yolov8m-pose.q</td>
<td>INT8 static</td>
      <td>1×3×640×640</td>
      <td>883.6</td>
      <td>51.0304</td>
      <td>19.60 FPS</td>
    </tr>
    <tr>
      <td>yolov8m-seg.q</td>
<td>INT8 static</td>
      <td>1×3×640×640</td>
      <td>897.3</td>
      <td>59.0153</td>
      <td>16.94 FPS</td>
    </tr>
    <tr>
      <td>yolov8m.q</td>
<td>INT8 static</td>
      <td>1×3×640×640</td>
      <td>787.2</td>
      <td>48.6478</td>
      <td>20.56 FPS</td>
    </tr>
    <tr>
      <td>yolov8m_no_dfl.q</td>
<td>INT8 static</td>
      <td>1×3×640×640</td>
      <td>774.7</td>
      <td>47.7015</td>
      <td>20.96 FPS</td>
    </tr>
    <tr>
      <td>yolov8n-pose.q</td>
<td>INT8 static</td>
      <td>1×3×640×640</td>
      <td>635.0</td>
      <td>15.5926</td>
      <td>64.13 FPS</td>
    </tr>
    <tr>
      <td>yolov8n-seg.q</td>
<td>INT8 static</td>
      <td>1×3×640×640</td>
      <td>646.8</td>
      <td>16.615</td>
      <td>60.19 FPS</td>
    </tr>
    <tr>
      <td>yolov8n.q</td>
<td>INT8 static</td>
      <td>1×3×640×640</td>
      <td>543.0</td>
      <td>14.0696</td>
      <td>71.08 FPS</td>
    </tr>
    <tr>
      <td>yolov8n_no_dfl.q</td>
<td>INT8 static</td>
      <td>1×3×640×640</td>
      <td>533.7</td>
      <td>12.7707</td>
      <td>78.30 FPS</td>
    </tr>
    <tr>
      <td>yolov8s-pose.q</td>
<td>INT8 static</td>
      <td>1×3×640×640</td>
      <td>642.2</td>
      <td>27.2614</td>
      <td>36.68 FPS</td>
    </tr>
    <tr>
      <td>yolov8s-seg.q</td>
<td>INT8 static</td>
      <td>1×3×640×640</td>
      <td>652.3</td>
      <td>30.5863</td>
      <td>32.69 FPS</td>
    </tr>
    <tr>
      <td>yolov8s-worldv2.dynq</td>
<td>INT8 dynamic</td>
      <td>1×3×640×640 (2 items)</td>
      <td>299.6</td>
      <td>557.8269</td>
      <td>1.79 FPS</td>
    </tr>
    <tr>
      <td>yolov8s.q</td>
<td>INT8 static</td>
      <td>1×3×640×640</td>
      <td>549.6</td>
      <td>25.0844</td>
      <td>39.87 FPS</td>
    </tr>
    <tr>
      <td>yolov8s_no_dfl.q</td>
<td>INT8 static</td>
      <td>1×3×640×640</td>
      <td>539.7</td>
      <td>23.9148</td>
      <td>41.82 FPS</td>
    </tr>
    <tr>
      <td>yolov8x.fp16</td>
      <td>FP16</td>
      <td>1×3×960×960</td>
      <td>358.5</td>
      <td>466.9399</td>
      <td>2.14 FPS</td>
    </tr>
    <tr>
      <td>yolov8x.q</td>
<td>INT8 static</td>
      <td>1×3×960×960</td>
      <td>1072.0</td>
      <td>260.6134</td>
      <td>3.84 FPS</td>
    </tr>
  </tbody>
</table>


**Speech Recognition** · 3 models

<table>
  <thead>
    <tr>
<th>Model</th>
<th>Data type</th>
<th>Input shape</th>
<th>Load (ms)</th>
<th>Inference (ms)</th>
<th>Throughput</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>ctc-epoch-20-avg-1-chunk-16-left-128.q</td>
<td>INT8 static</td>
      <td>1×45×80 (99 items)</td>
      <td>13918.8</td>
      <td>98.1087</td>
      <td>10.19 ops/s</td>
    </tr>
    <tr>
      <td>SenseVoice</td>
<td>INT8 dynamic</td>
      <td>—</td>
      <td>—</td>
      <td>—</td>
      <td>—</td>
    </tr>
    <tr>
      <td>SenseVoice Optimized</td>
<td>INT8 static</td>
      <td>1×100×560 (4 items)</td>
      <td>6045.7</td>
      <td>167.9832</td>
      <td>5.95 ops/s</td>
    </tr>
  </tbody>
</table>


**Speech Synthesis** · 7 models

<table>
  <thead>
    <tr>
<th>Model</th>
<th>Data type</th>
<th>Input shape</th>
<th>Load (ms)</th>
<th>Inference (ms)</th>
<th>Throughput</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>kokoro-v1.0-en.q</td>
<td>INT8 static</td>
      <td>1×40 (3 items)</td>
      <td>3577.6</td>
      <td>5674.3869</td>
      <td>0.18 ops/s</td>
    </tr>
    <tr>
      <td>kokoro-v1.1-zh.q</td>
<td>INT8 static</td>
      <td>1×40 (3 items)</td>
      <td>4465.9</td>
      <td>4835.5494</td>
      <td>0.21 ops/s</td>
    </tr>
    <tr>
      <td>matcha-icefall-en_US-ljspeech · model-steps-3.q</td>
<td>INT8 static</td>
      <td>1×48 (4 items)</td>
      <td>3568.3</td>
      <td>235.306</td>
      <td>4.25 ops/s</td>
    </tr>
    <tr>
      <td>matcha-icefall-zh-baker · model-steps-3.q</td>
<td>INT8 static</td>
      <td>1×48 (4 items)</td>
      <td>3574.4</td>
      <td>579.1148</td>
      <td>1.73 ops/s</td>
    </tr>
    <tr>
      <td>matcha-icefall-zh-en · model-steps-3.q</td>
<td>INT8 static</td>
      <td>1×48 (4 items)</td>
      <td>3576.1</td>
      <td>615.0739</td>
      <td>1.63 ops/s</td>
    </tr>
    <tr>
      <td>vocos-16khz-univ.q</td>
<td>INT8 static</td>
      <td>1×80×200</td>
      <td>124.1</td>
      <td>11.8961</td>
      <td>84.06 ops/s</td>
    </tr>
    <tr>
      <td>vocos-22khz-univ.q</td>
<td>INT8 static</td>
      <td>1×80×200</td>
      <td>124.0</td>
      <td>11.9937</td>
      <td>83.38 ops/s</td>
    </tr>
  </tbody>
</table>


**Delivery Use Cases** · 2 models

<table>
  <thead>
    <tr>
<th>Model</th>
<th>Data type</th>
<th>Input shape</th>
<th>Load (ms)</th>
<th>Inference (ms)</th>
<th>Throughput</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>LAS2-M</td>
      <td>FP16</td>
      <td>1×3×288×384 (2 items)</td>
      <td>428.0</td>
      <td>38.4232</td>
      <td>26.03 pairs/s</td>
    </tr>
    <tr>
<td>Laya multilingual</td>
<td>INT8 static</td>
      <td>2×96 (5 items)</td>
      <td>2877.1</td>
      <td>297.7464</td>
      <td>6.72 questions/s</td>
    </tr>
  </tbody>
</table>


### ONNX Runtime · 8 Threads

121 models in total.

**Vision** · 109 models

<table>
  <thead>
    <tr>
<th>Model</th>
<th>Data type</th>
<th>Input shape</th>
<th>Load (ms)</th>
<th>Inference (ms)</th>
<th>Throughput</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>2d106det</td>
      <td>FP32</td>
      <td>1×3×192×192</td>
      <td>86.8</td>
      <td>4.8065</td>
      <td>208.05 FPS</td>
    </tr>
    <tr>
      <td>adaface_ir101_webface12m_merged.dynq</td>
<td>INT8 dynamic</td>
      <td>1×3×112×112</td>
      <td>318.7</td>
      <td>89.3864</td>
      <td>11.19 FPS</td>
    </tr>
    <tr>
      <td>arcface_mobilefacenet_cut.q</td>
<td>INT8 static</td>
      <td>1×3×112×112</td>
      <td>295.9</td>
      <td>2.1887</td>
      <td>456.89 FPS</td>
    </tr>
    <tr>
      <td>avtrack_deit_depth4.q</td>
<td>INT8 static</td>
      <td>1×3×128×128 (2 items)</td>
      <td>341.6</td>
      <td>4.8625</td>
      <td>205.66 ops/s</td>
    </tr>
    <tr>
      <td>avtrack_deit_depth6.q</td>
<td>INT8 static</td>
      <td>1×3×128×128 (2 items)</td>
      <td>442.0</td>
      <td>6.6769</td>
      <td>149.77 ops/s</td>
    </tr>
    <tr>
      <td>BANet 2D Small</td>
<td>INT8 static</td>
      <td>2×3×512×640</td>
      <td>2729.7</td>
      <td>77.5444</td>
      <td>12.90 pairs/s</td>
    </tr>
    <tr>
      <td>clip_text</td>
      <td>FP32</td>
      <td>4×77</td>
      <td>2018.8</td>
      <td>178.8555</td>
      <td>5.59 ops/s</td>
    </tr>
    <tr>
      <td>cosplace_resnet50_512.q</td>
<td>INT8 static</td>
      <td>1×3×512×512</td>
      <td>569.3</td>
      <td>22.1777</td>
      <td>45.09 FPS</td>
    </tr>
    <tr>
      <td>deimv2m.fp16</td>
      <td>FP16</td>
      <td>1×3×640×640 (2 items)</td>
      <td>1521.2</td>
      <td>198.9919</td>
      <td>5.03 FPS</td>
    </tr>
    <tr>
      <td>deimv2n.fp16</td>
      <td>FP16</td>
      <td>1×3×640×640 (2 items)</td>
      <td>635.6</td>
      <td>30.477</td>
      <td>32.81 FPS</td>
    </tr>
    <tr>
      <td>deimv2s.fp16</td>
      <td>FP16</td>
      <td>1×3×640×640 (2 items)</td>
      <td>1452.4</td>
      <td>148.988</td>
      <td>6.71 FPS</td>
    </tr>
    <tr>
      <td>det_10g.q</td>
<td>INT8 static</td>
      <td>1×3×640×640</td>
      <td>566.7</td>
      <td>21.5412</td>
      <td>46.42 FPS</td>
    </tr>
    <tr>
      <td>det_10g_fixed.q</td>
<td>INT8 static</td>
      <td>1×3×640×640</td>
      <td>300.1</td>
      <td>12.9465</td>
      <td>77.24 FPS</td>
    </tr>
    <tr>
      <td>efficientnet_v1_b0.fp16</td>
      <td>FP16</td>
      <td>1×3×224×224</td>
      <td>122.7</td>
      <td>9.7578</td>
      <td>102.48 FPS</td>
    </tr>
    <tr>
      <td>efficientnet_v1_b0.q</td>
<td>INT8 static</td>
      <td>1×3×224×224</td>
      <td>639.9</td>
      <td>7.7368</td>
      <td>129.25 FPS</td>
    </tr>
    <tr>
      <td>efficientnet_v1_b1.fp16</td>
      <td>FP16</td>
      <td>1×3×224×224</td>
      <td>164.1</td>
      <td>13.9434</td>
      <td>71.72 FPS</td>
    </tr>
    <tr>
      <td>efficientnet_v1_b1.q</td>
<td>INT8 static</td>
      <td>1×3×224×224</td>
      <td>863.5</td>
      <td>11.2056</td>
      <td>89.24 FPS</td>
    </tr>
    <tr>
      <td>efficientnet_v2_s.fp16</td>
      <td>FP16</td>
      <td>1×3×224×224</td>
      <td>262.9</td>
      <td>18.5983</td>
      <td>53.77 FPS</td>
    </tr>
    <tr>
      <td>efficientnet_v2_s.q</td>
<td>INT8 static</td>
      <td>1×3×224×224</td>
      <td>1525.5</td>
      <td>11.299</td>
      <td>88.50 FPS</td>
    </tr>
    <tr>
      <td>emotion_lstm_affwild2_final.q</td>
<td>INT8 static</td>
      <td>1×10×512</td>
      <td>44.1</td>
      <td>6.4874</td>
      <td>154.14 ops/s</td>
    </tr>
    <tr>
      <td>emotion_resnet50_features.dynq</td>
<td>INT8 dynamic</td>
      <td>1×3×224×224</td>
      <td>129.3</td>
      <td>41.5344</td>
      <td>24.08 FPS</td>
    </tr>
    <tr>
      <td>emotion_resnet50_final.q</td>
<td>INT8 static</td>
      <td>1×3×224×224</td>
      <td>289.1</td>
      <td>5.4024</td>
      <td>185.10 FPS</td>
    </tr>
    <tr>
      <td>genderage.q</td>
<td>INT8 static</td>
      <td>1×3×96×96</td>
      <td>140.9</td>
      <td>0.5486</td>
      <td>1822.82 FPS</td>
    </tr>
    <tr>
      <td>image_encoder.fp16</td>
      <td>FP16</td>
      <td>1×3×256×256</td>
      <td>682.1</td>
      <td>49.6875</td>
      <td>20.13 FPS</td>
    </tr>
    <tr>
      <td>lightglue_for_superpoint_512_depth1.fp16</td>
      <td>FP16</td>
      <td>2×512×2 (2 items)</td>
      <td>—</td>
      <td>—</td>
      <td>—</td>
    </tr>
    <tr>
      <td>lightglue_for_superpoint_512_depth9.fp16</td>
      <td>FP16</td>
      <td>2×512×2 (2 items)</td>
      <td>—</td>
      <td>—</td>
      <td>—</td>
    </tr>
    <tr>
      <td>mixformer_v2.q</td>
<td>INT8 static</td>
      <td>1×3×112×112 (3 items)</td>
      <td>475.1</td>
      <td>11.1365</td>
      <td>89.79 ops/s</td>
    </tr>
    <tr>
      <td>mobileclip.q</td>
<td>INT8 static</td>
      <td>1×77</td>
      <td>967.1</td>
      <td>19.0334</td>
      <td>52.54 ops/s</td>
    </tr>
    <tr>
      <td>mobilenet_v1.q</td>
<td>INT8 static</td>
      <td>1×3×224×224</td>
      <td>151.8</td>
      <td>1.6057</td>
      <td>622.78 FPS</td>
    </tr>
    <tr>
      <td>mobilenet_v2.q</td>
<td>INT8 static</td>
      <td>1×3×224×224</td>
      <td>246.0</td>
      <td>1.8699</td>
      <td>534.79 FPS</td>
    </tr>
    <tr>
      <td>mobilenet_v3_large.fp16</td>
      <td>FP16</td>
      <td>1×3×224×224</td>
      <td>102.8</td>
      <td>4.6166</td>
      <td>216.61 FPS</td>
    </tr>
    <tr>
      <td>mobilenet_v3_small.fp16</td>
      <td>FP16</td>
      <td>1×3×224×224</td>
      <td>88.3</td>
      <td>2.7686</td>
      <td>361.19 FPS</td>
    </tr>
    <tr>
      <td>mobilesam_decoder_sim.dynq</td>
<td>INT8 dynamic</td>
      <td>1×256×28×28 (5 items)</td>
      <td>349.0</td>
      <td>16.1035</td>
      <td>62.10 ops/s</td>
    </tr>
    <tr>
      <td>mobilesam_encoder_tiny_sim.fp16</td>
      <td>FP16</td>
      <td>1×3×448×448</td>
      <td>178.5</td>
      <td>39.4239</td>
      <td>25.37 FPS</td>
    </tr>
    <tr>
      <td>mobileseg_mobilenetv2_cityscapes_1024x512.q</td>
<td>INT8 static</td>
      <td>1×3×512×1024</td>
      <td>687.1</td>
      <td>15.8981</td>
      <td>62.90 FPS</td>
    </tr>
    <tr>
      <td>nanotrack_backbone1</td>
      <td>FP32</td>
      <td>1×3×127×127</td>
      <td>66.4</td>
      <td>1.9871</td>
      <td>503.25 FPS</td>
    </tr>
    <tr>
      <td>nanotrack_backbone2.q</td>
<td>INT8 static</td>
      <td>1×3×255×255</td>
      <td>136.5</td>
      <td>1.6563</td>
      <td>603.76 FPS</td>
    </tr>
    <tr>
      <td>nanotrack_head.q</td>
<td>INT8 static</td>
      <td>1×96×8×8 (2 items)</td>
      <td>132.0</td>
      <td>0.4144</td>
      <td>2413.13 ops/s</td>
    </tr>
    <tr>
      <td>ocsort_yoloxs_sim.fp32</td>
      <td>FP32</td>
      <td>1×3×608×1088</td>
      <td>172.6</td>
      <td>327.4922</td>
      <td>3.05 FPS</td>
    </tr>
    <tr>
      <td>PP-OCRv6_small_det_640x640.fp16</td>
      <td>FP16</td>
      <td>1×3×640×640</td>
      <td>102.1</td>
      <td>44.5417</td>
      <td>22.45 FPS</td>
    </tr>
    <tr>
      <td>PP-OCRv6_small_rec_48x320.dynq</td>
<td>INT8 dynamic</td>
      <td>1×3×48×320</td>
      <td>131.0</td>
      <td>12.0681</td>
      <td>82.86 FPS</td>
    </tr>
    <tr>
      <td>PP-OCRv6_tiny_det_640x640.fp16</td>
      <td>FP16</td>
      <td>1×3×640×640</td>
      <td>91.9</td>
      <td>25.8725</td>
      <td>38.65 FPS</td>
    </tr>
    <tr>
      <td>PP-OCRv6_tiny_rec_48x320.dynq</td>
<td>INT8 dynamic</td>
      <td>1×3×48×320</td>
      <td>70.6</td>
      <td>3.054</td>
      <td>327.44 FPS</td>
    </tr>
    <tr>
      <td>pp_liteseg.q</td>
<td>INT8 static</td>
      <td>1×3×512×1024</td>
      <td>794.3</td>
      <td>122.7581</td>
      <td>8.15 FPS</td>
    </tr>
    <tr>
      <td>resnet18.q</td>
<td>INT8 static</td>
      <td>1×3×224×224</td>
      <td>118.3</td>
      <td>2.2268</td>
      <td>449.07 FPS</td>
    </tr>
    <tr>
      <td>resnet50.b4.q</td>
<td>INT8 static</td>
      <td>4×3×224×224</td>
      <td>232.8</td>
      <td>15.0482</td>
      <td>265.81 images/s</td>
    </tr>
    <tr>
      <td>resnet50.fp16</td>
      <td>FP16</td>
      <td>1×3×224×224</td>
      <td>168.7</td>
      <td>12.0204</td>
      <td>83.19 FPS</td>
    </tr>
    <tr>
      <td>resnet50.q</td>
<td>INT8 static</td>
      <td>1×3×224×224</td>
      <td>286.2</td>
      <td>5.4645</td>
      <td>183.00 FPS</td>
    </tr>
    <tr>
      <td>rfdetr-medium.fp16</td>
      <td>FP16</td>
      <td>1×3×576×576</td>
      <td>864.9</td>
      <td>91.2361</td>
      <td>10.96 FPS</td>
    </tr>
    <tr>
      <td>rfdetr-nano.fp16</td>
      <td>FP16</td>
      <td>1×3×384×384</td>
      <td>731.8</td>
      <td>34.3156</td>
      <td>29.14 FPS</td>
    </tr>
    <tr>
      <td>rfdetr-small.fp16</td>
      <td>FP16</td>
      <td>1×3×512×512</td>
      <td>797.8</td>
      <td>56.7743</td>
      <td>17.61 FPS</td>
    </tr>
    <tr>
      <td>rtdetr_r18.fp16</td>
      <td>FP16</td>
      <td>1×3×640×640 (2 items)</td>
      <td>595.0</td>
      <td>55.1402</td>
      <td>18.14 FPS</td>
    </tr>
    <tr>
      <td>rtdetrv2_s.fp16</td>
      <td>FP16</td>
      <td>1×3×640×640 (2 items)</td>
      <td>570.9</td>
      <td>56.0562</td>
      <td>17.84 FPS</td>
    </tr>
    <tr>
      <td>rtmpose_m.fp16</td>
      <td>FP16</td>
      <td>1×3×256×192</td>
      <td>272.9</td>
      <td>10.4211</td>
      <td>95.96 FPS</td>
    </tr>
    <tr>
      <td>rtmpose_s.fp16</td>
      <td>FP16</td>
      <td>1×3×256×192</td>
      <td>181.9</td>
      <td>5.8506</td>
      <td>170.92 FPS</td>
    </tr>
    <tr>
      <td>siglip2_text_encoder.dynq</td>
<td>INT8 dynamic</td>
      <td>1×64</td>
      <td>5269.7</td>
      <td>35.4767</td>
      <td>28.19 ops/s</td>
    </tr>
    <tr>
      <td>siglip2_vision_encoder_fp16_proj.dynq</td>
<td>INT8 dynamic</td>
      <td>1×3×224×224</td>
      <td>1138.4</td>
      <td>56.5424</td>
      <td>17.69 FPS</td>
    </tr>
    <tr>
      <td>stgcn.dynq</td>
<td>INT8 dynamic</td>
      <td>1×3×30×14 (2 items)</td>
      <td>230.8</td>
      <td>51.2507</td>
      <td>19.51 ops/s</td>
    </tr>
    <tr>
      <td>stgcn.fp32</td>
      <td>FP32</td>
      <td>1×3×30×14 (2 items)</td>
      <td>231.9</td>
      <td>411.8631</td>
      <td>2.43 ops/s</td>
    </tr>
    <tr>
      <td>superpoint_512x512_top512_batch1</td>
      <td>FP32</td>
      <td>1×1×512×512</td>
      <td>77.8</td>
      <td>364.5834</td>
      <td>2.74 FPS</td>
    </tr>
    <tr>
      <td>superpoint_512x512_top512_batch1.q</td>
<td>INT8 static</td>
      <td>1×1×512×512</td>
      <td>127.3</td>
      <td>25.6731</td>
      <td>38.95 FPS</td>
    </tr>
    <tr>
      <td>text_encoder</td>
      <td>FP32</td>
      <td>1×77</td>
      <td>2492.4</td>
      <td>118.0248</td>
      <td>8.47 ops/s</td>
    </tr>
    <tr>
      <td>vit_b_16.fp16</td>
      <td>FP16</td>
      <td>1×3×224×224</td>
      <td>448.3</td>
      <td>35.7181</td>
      <td>28.00 FPS</td>
    </tr>
    <tr>
      <td>vit_b_16.q</td>
<td>INT8 static</td>
      <td>1×3×224×224</td>
      <td>678.3</td>
      <td>23.234</td>
      <td>43.04 FPS</td>
    </tr>
    <tr>
      <td>w600k_r50.q</td>
<td>INT8 static</td>
      <td>1×3×112×112</td>
      <td>513.6</td>
      <td>11.5322</td>
      <td>86.71 FPS</td>
    </tr>
    <tr>
      <td>yolo11m.q</td>
<td>INT8 static</td>
      <td>1×3×640×640</td>
      <td>1222.9</td>
      <td>40.339</td>
      <td>24.79 FPS</td>
    </tr>
    <tr>
      <td>yolo11n.q</td>
<td>INT8 static</td>
      <td>1×3×640×640</td>
      <td>856.3</td>
      <td>11.1354</td>
      <td>89.80 FPS</td>
    </tr>
    <tr>
      <td>yolo11s.q</td>
<td>INT8 static</td>
      <td>1×3×640×640</td>
      <td>874.2</td>
      <td>18.6977</td>
      <td>53.48 FPS</td>
    </tr>
    <tr>
      <td>yolo12m.q</td>
<td>INT8 static</td>
      <td>1×3×640×640</td>
      <td>1665.0</td>
      <td>70.2222</td>
      <td>14.24 FPS</td>
    </tr>
    <tr>
      <td>yolo12n.q</td>
<td>INT8 static</td>
      <td>1×3×640×640</td>
      <td>1480.1</td>
      <td>22.1981</td>
      <td>45.05 FPS</td>
    </tr>
    <tr>
      <td>yolo12s.q</td>
<td>INT8 static</td>
      <td>1×3×640×640</td>
      <td>1501.3</td>
      <td>37.2073</td>
      <td>26.88 FPS</td>
    </tr>
    <tr>
      <td>yolo26m-depth.fp16</td>
      <td>FP16</td>
      <td>1×3×768×768</td>
      <td>407.5</td>
      <td>115.94</td>
      <td>8.63 FPS</td>
    </tr>
    <tr>
      <td>yolo26m-seg.fp16</td>
      <td>FP16</td>
      <td>1×3×640×640</td>
      <td>480.4</td>
      <td>99.8796</td>
      <td>10.01 FPS</td>
    </tr>
    <tr>
      <td>yolo26m-sem.fp16</td>
      <td>FP16</td>
      <td>1×3×512×1024</td>
      <td>155.1</td>
      <td>96.2011</td>
      <td>10.39 FPS</td>
    </tr>
    <tr>
      <td>yolo26m.q</td>
<td>INT8 static</td>
      <td>1×3×640×640</td>
      <td>2423.1</td>
      <td>49.4036</td>
      <td>20.24 FPS</td>
    </tr>
    <tr>
      <td>yolo26n-depth.fp16</td>
      <td>FP16</td>
      <td>1×3×768×768</td>
      <td>282.8</td>
      <td>40.3441</td>
      <td>24.79 FPS</td>
    </tr>
    <tr>
      <td>yolo26n-seg.fp16</td>
      <td>FP16</td>
      <td>1×3×640×640</td>
      <td>338.1</td>
      <td>20.1214</td>
      <td>49.70 FPS</td>
    </tr>
    <tr>
      <td>yolo26n-sem.fp16</td>
      <td>FP16</td>
      <td>1×3×512×1024</td>
      <td>103.1</td>
      <td>35.2883</td>
      <td>28.34 FPS</td>
    </tr>
    <tr>
      <td>yolo26n.q</td>
<td>INT8 static</td>
      <td>1×3×640×640</td>
      <td>2026.1</td>
      <td>15.6047</td>
      <td>64.08 FPS</td>
    </tr>
    <tr>
      <td>yolo26s-depth.fp16</td>
      <td>FP16</td>
      <td>1×3×768×768</td>
      <td>319.9</td>
      <td>58.2261</td>
      <td>17.17 FPS</td>
    </tr>
    <tr>
      <td>yolo26s-seg.fp16</td>
      <td>FP16</td>
      <td>1×3×640×640</td>
      <td>376.5</td>
      <td>39.0918</td>
      <td>25.58 FPS</td>
    </tr>
    <tr>
      <td>yolo26s-sem.fp16</td>
      <td>FP16</td>
      <td>1×3×512×1024</td>
      <td>118.5</td>
      <td>49.8083</td>
      <td>20.08 FPS</td>
    </tr>
    <tr>
      <td>yolo26s.q</td>
<td>INT8 static</td>
      <td>1×3×640×640</td>
      <td>2105.5</td>
      <td>24.8169</td>
      <td>40.30 FPS</td>
    </tr>
    <tr>
      <td>yoloe-v8s-seg.dynq</td>
<td>INT8 dynamic</td>
      <td>1×3×640×640 (2 items)</td>
      <td>299.2</td>
      <td>477.1767</td>
      <td>2.10 FPS</td>
    </tr>
    <tr>
      <td>yoloe26n_text_sim.fp16</td>
      <td>FP16</td>
      <td>1×77</td>
      <td>814.0</td>
      <td>12.6128</td>
      <td>79.28 ops/s</td>
    </tr>
    <tr>
      <td>yoloe26n_vp_det_sim.fp16</td>
      <td>FP16</td>
      <td>1×3×640×640 (2 items)</td>
      <td>175.9</td>
      <td>20.0038</td>
      <td>49.99 FPS</td>
    </tr>
    <tr>
      <td>yoloe26n_vpe_sim.fp16</td>
      <td>FP16</td>
      <td>—</td>
      <td>—</td>
      <td>—</td>
      <td>—</td>
    </tr>
    <tr>
      <td>yolop-288-512-sim.q</td>
<td>INT8 static</td>
      <td>1×3×288×512</td>
      <td>1279.3</td>
      <td>37.6038</td>
      <td>26.59 FPS</td>
    </tr>
    <tr>
      <td>yolopv2_288x512_sim.q</td>
<td>INT8 static</td>
      <td>1×3×288×512</td>
      <td>1431.2</td>
      <td>38.8652</td>
      <td>25.73 FPS</td>
    </tr>
    <tr>
      <td>yolov5_gesture.q</td>
<td>INT8 static</td>
      <td>1×3×640×640</td>
      <td>457.3</td>
      <td>13.3798</td>
      <td>74.74 FPS</td>
    </tr>
    <tr>
      <td>yolov5n-face_cut.q</td>
<td>INT8 static</td>
      <td>1×3×640×640</td>
      <td>851.7</td>
      <td>17.891</td>
      <td>55.89 FPS</td>
    </tr>
    <tr>
      <td>yolov5n.q</td>
<td>INT8 static</td>
      <td>1×3×640×640</td>
      <td>691.1</td>
      <td>10.186</td>
      <td>98.17 FPS</td>
    </tr>
    <tr>
      <td>yolov5s.q</td>
<td>INT8 static</td>
      <td>1×3×640×640</td>
      <td>699.7</td>
      <td>16.5656</td>
      <td>60.37 FPS</td>
    </tr>
    <tr>
      <td>yolov8_fire.q</td>
<td>INT8 static</td>
      <td>1×3×640×640</td>
      <td>555.4</td>
      <td>16.53</td>
      <td>60.50 FPS</td>
    </tr>
    <tr>
      <td>yolov8m-pose.q</td>
<td>INT8 static</td>
      <td>1×3×640×640</td>
      <td>967.4</td>
      <td>34.8746</td>
      <td>28.67 FPS</td>
    </tr>
    <tr>
      <td>yolov8m-seg.q</td>
<td>INT8 static</td>
      <td>1×3×640×640</td>
      <td>986.5</td>
      <td>39.7526</td>
      <td>25.16 FPS</td>
    </tr>
    <tr>
      <td>yolov8m.q</td>
<td>INT8 static</td>
      <td>1×3×640×640</td>
      <td>862.9</td>
      <td>33.0445</td>
      <td>30.26 FPS</td>
    </tr>
    <tr>
      <td>yolov8m_no_dfl.q</td>
<td>INT8 static</td>
      <td>1×3×640×640</td>
      <td>852.8</td>
      <td>32.0549</td>
      <td>31.20 FPS</td>
    </tr>
    <tr>
      <td>yolov8n-pose.q</td>
<td>INT8 static</td>
      <td>1×3×640×640</td>
      <td>694.3</td>
      <td>11.2655</td>
      <td>88.77 FPS</td>
    </tr>
    <tr>
      <td>yolov8n-seg.q</td>
<td>INT8 static</td>
      <td>1×3×640×640</td>
      <td>705.6</td>
      <td>11.7536</td>
      <td>85.08 FPS</td>
    </tr>
    <tr>
      <td>yolov8n.q</td>
<td>INT8 static</td>
      <td>1×3×640×640</td>
      <td>595.1</td>
      <td>10.1112</td>
      <td>98.90 FPS</td>
    </tr>
    <tr>
      <td>yolov8n_no_dfl.q</td>
<td>INT8 static</td>
      <td>1×3×640×640</td>
      <td>584.8</td>
      <td>8.8482</td>
      <td>113.02 FPS</td>
    </tr>
    <tr>
      <td>yolov8s-pose.q</td>
<td>INT8 static</td>
      <td>1×3×640×640</td>
      <td>699.6</td>
      <td>18.8981</td>
      <td>52.92 FPS</td>
    </tr>
    <tr>
      <td>yolov8s-seg.q</td>
<td>INT8 static</td>
      <td>1×3×640×640</td>
      <td>717.4</td>
      <td>20.9103</td>
      <td>47.82 FPS</td>
    </tr>
    <tr>
      <td>yolov8s-worldv2.dynq</td>
<td>INT8 dynamic</td>
      <td>1×3×640×640 (2 items)</td>
      <td>335.2</td>
      <td>464.6273</td>
      <td>2.15 FPS</td>
    </tr>
    <tr>
      <td>yolov8s.q</td>
<td>INT8 static</td>
      <td>1×3×640×640</td>
      <td>602.3</td>
      <td>17.3293</td>
      <td>57.71 FPS</td>
    </tr>
    <tr>
      <td>yolov8s_no_dfl.q</td>
<td>INT8 static</td>
      <td>1×3×640×640</td>
      <td>593.3</td>
      <td>16.1365</td>
      <td>61.97 FPS</td>
    </tr>
    <tr>
      <td>yolov8x.fp16</td>
      <td>FP16</td>
      <td>1×3×960×960</td>
      <td>404.0</td>
      <td>279.9748</td>
      <td>3.57 FPS</td>
    </tr>
    <tr>
      <td>yolov8x.q</td>
<td>INT8 static</td>
      <td>1×3×960×960</td>
      <td>1173.9</td>
      <td>166.2525</td>
      <td>6.01 FPS</td>
    </tr>
  </tbody>
</table>


**Speech Recognition** · 3 models

<table>
  <thead>
    <tr>
<th>Model</th>
<th>Data type</th>
<th>Input shape</th>
<th>Load (ms)</th>
<th>Inference (ms)</th>
<th>Throughput</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>ctc-epoch-20-avg-1-chunk-16-left-128.q</td>
<td>INT8 static</td>
      <td>1×45×80 (99 items)</td>
      <td>15557.0</td>
      <td>97.6418</td>
      <td>10.24 ops/s</td>
    </tr>
    <tr>
      <td>SenseVoice</td>
<td>INT8 dynamic</td>
      <td>—</td>
      <td>—</td>
      <td>—</td>
      <td>—</td>
    </tr>
    <tr>
      <td>SenseVoice Optimized</td>
<td>INT8 static</td>
      <td>1×100×560 (4 items)</td>
      <td>6715.1</td>
      <td>172.9706</td>
      <td>5.78 ops/s</td>
    </tr>
  </tbody>
</table>


**Speech Synthesis** · 7 models

<table>
  <thead>
    <tr>
<th>Model</th>
<th>Data type</th>
<th>Input shape</th>
<th>Load (ms)</th>
<th>Inference (ms)</th>
<th>Throughput</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>kokoro-v1.0-en.q</td>
<td>INT8 static</td>
      <td>1×40 (3 items)</td>
      <td>3951.9</td>
      <td>4872.731</td>
      <td>0.21 ops/s</td>
    </tr>
    <tr>
      <td>kokoro-v1.1-zh.q</td>
<td>INT8 static</td>
      <td>1×40 (3 items)</td>
      <td>4955.7</td>
      <td>4164.4512</td>
      <td>0.24 ops/s</td>
    </tr>
    <tr>
      <td>matcha-icefall-en_US-ljspeech · model-steps-3.q</td>
<td>INT8 static</td>
      <td>1×48 (4 items)</td>
      <td>3979.7</td>
      <td>234.4978</td>
      <td>4.26 ops/s</td>
    </tr>
    <tr>
      <td>matcha-icefall-zh-baker · model-steps-3.q</td>
<td>INT8 static</td>
      <td>1×48 (4 items)</td>
      <td>3982.4</td>
      <td>559.556</td>
      <td>1.79 ops/s</td>
    </tr>
    <tr>
      <td>matcha-icefall-zh-en · model-steps-3.q</td>
<td>INT8 static</td>
      <td>1×48 (4 items)</td>
      <td>3971.4</td>
      <td>608.9446</td>
      <td>1.64 ops/s</td>
    </tr>
    <tr>
      <td>vocos-16khz-univ.q</td>
<td>INT8 static</td>
      <td>1×80×200</td>
      <td>137.1</td>
      <td>10.1505</td>
      <td>98.52 ops/s</td>
    </tr>
    <tr>
      <td>vocos-22khz-univ.q</td>
<td>INT8 static</td>
      <td>1×80×200</td>
      <td>137.7</td>
      <td>10.2597</td>
      <td>97.47 ops/s</td>
    </tr>
  </tbody>
</table>


**Delivery Use Cases** · 2 models

<table>
  <thead>
    <tr>
<th>Model</th>
<th>Data type</th>
<th>Input shape</th>
<th>Load (ms)</th>
<th>Inference (ms)</th>
<th>Throughput</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>LAS2-M</td>
      <td>FP16</td>
      <td>1×3×288×384 (2 items)</td>
      <td>470.1</td>
      <td>24.3001</td>
      <td>41.15 pairs/s</td>
    </tr>
    <tr>
<td>Laya multilingual</td>
<td>INT8 static</td>
      <td>2×96 (5 items)</td>
      <td>3204.2</td>
      <td>259.19</td>
      <td>7.72 questions/s</td>
    </tr>
  </tbody>
</table>
