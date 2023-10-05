<html>
<body>
<!--StartFragment--><!DOCTYPE html><h1 cid="n0" mdtype="heading" class="md-end-block md-heading" style="box-sizing: border-box; break-after: avoid-page; break-inside: avoid; orphans: 4; font-size: 2.25em; margin-top: 1rem; margin-bottom: 1rem; position: relative; font-weight: bold; line-height: 1.2; cursor: text; border-bottom: 1px solid rgb(238, 238, 238); white-space: pre-wrap; color: rgb(51, 51, 51); font-family: &quot;Open Sans&quot;, &quot;Clear Sans&quot;, &quot;Helvetica Neue&quot;, Helvetica, Arial, sans-serif; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-style: initial; text-decoration-color: initial;"><span md-inline="plain" class="md-plain md-expand" style="box-sizing: border-box;">[LAB#3] GPIO Digital InOut 7-segment</span></h1><p cid="n2" mdtype="paragraph" class="md-end-block md-p" style="box-sizing: border-box; line-height: inherit; orphans: 4; margin: 0.8em 0px; white-space: pre-wrap; position: relative; color: rgb(51, 51, 51); font-family: &quot;Open Sans&quot;, &quot;Clear Sans&quot;, &quot;Helvetica Neue&quot;, Helvetica, Arial, sans-serif; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-style: initial; text-decoration-color: initial;"><span md-inline="strong" class="md-pair-s " style="box-sizing: border-box;"><strong style="box-sizing: border-box;"><span md-inline="plain" class="md-plain" style="box-sizing: border-box;">Date: Dec.6.2023</span></strong></span></p><p cid="n3" mdtype="paragraph" class="md-end-block md-p" style="box-sizing: border-box; line-height: inherit; orphans: 4; margin: 0.8em 0px; white-space: pre-wrap; position: relative; color: rgb(51, 51, 51); font-family: &quot;Open Sans&quot;, &quot;Clear Sans&quot;, &quot;Helvetica Neue&quot;, Helvetica, Arial, sans-serif; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-style: initial; text-decoration-color: initial;"><span md-inline="strong" class="md-pair-s " style="box-sizing: border-box;"><strong style="box-sizing: border-box;"><span md-inline="plain" class="md-plain" style="box-sizing: border-box;">Author: 21900416 Gyeonheal An</span></strong></span></p><p cid="n4" mdtype="paragraph" class="md-end-block md-p" style="box-sizing: border-box; line-height: inherit; orphans: 4; margin: 0.8em 0px; white-space: pre-wrap; position: relative; color: rgb(51, 51, 51); font-family: &quot;Open Sans&quot;, &quot;Clear Sans&quot;, &quot;Helvetica Neue&quot;, Helvetica, Arial, sans-serif; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-style: initial; text-decoration-color: initial;"><span md-inline="strong" class="md-pair-s " style="box-sizing: border-box;"><strong style="box-sizing: border-box;"><span md-inline="plain" class="md-plain" style="box-sizing: border-box;">Github: </span><span md-inline="url" class="md-link md-pair-s" spellcheck="false" style="box-sizing: border-box; word-break: break-all;"><a href="https://github.com/AnGyeonheal/Embedded_Control" style="box-sizing: border-box; cursor: pointer; color: rgb(65, 131, 196); -webkit-user-drag: none;">https://github.com/AnGyeonheal/Embedded_Control</a></span></strong></span></p><p cid="n5" mdtype="paragraph" class="md-end-block md-p" style="box-sizing: border-box; line-height: inherit; orphans: 4; margin: 0.8em 0px; white-space: pre-wrap; position: relative; color: rgb(51, 51, 51); font-family: &quot;Open Sans&quot;, &quot;Clear Sans&quot;, &quot;Helvetica Neue&quot;, Helvetica, Arial, sans-serif; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-style: initial; text-decoration-color: initial;"><span md-inline="strong" class="md-pair-s " style="box-sizing: border-box;"><strong style="box-sizing: border-box;"><span md-inline="plain" class="md-plain" style="box-sizing: border-box;">Demo Video: </span></strong></span><span md-inline="url" class="md-link md-pair-s" spellcheck="false" style="box-sizing: border-box; word-break: break-all;"><a href="https://www.youtube.com/watch?v=A_POSQJDsKc&amp;ab_channel=%ED%95%9C%EB%8F%99%EB%8C%80%ED%95%99%EA%B5%90%EC%95%88%EA%B2%AC%ED%9E%90" style="box-sizing: border-box; cursor: pointer; color: rgb(65, 131, 196); -webkit-user-drag: none;">https://www.youtube.com/watch?v=A_POSQJDsKc&amp;ab_channel=%ED%95%9C%EB%8F%99%EB%8C%80%ED%95%99%EA%B5%90%EC%95%88%EA%B2%AC%ED%9E%90</a></span></p><h2 cid="n6" mdtype="heading" class="md-end-block md-heading" style="box-sizing: border-box; break-after: avoid-page; break-inside: avoid; orphans: 4; font-size: 1.75em; margin-top: 1rem; margin-bottom: 1rem; position: relative; font-weight: bold; line-height: 1.225; cursor: text; border-bottom: 1px solid rgb(238, 238, 238); white-space: pre-wrap; color: rgb(51, 51, 51); font-family: &quot;Open Sans&quot;, &quot;Clear Sans&quot;, &quot;Helvetica Neue&quot;, Helvetica, Arial, sans-serif; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-style: initial; text-decoration-color: initial;"><span md-inline="plain" class="md-plain" style="box-sizing: border-box;">I. Introduction</span></h2><p cid="n7" mdtype="paragraph" class="md-end-block md-p" style="box-sizing: border-box; line-height: inherit; orphans: 4; margin: 0.8em 0px; white-space: pre-wrap; position: relative; color: rgb(51, 51, 51); font-family: &quot;Open Sans&quot;, &quot;Clear Sans&quot;, &quot;Helvetica Neue&quot;, Helvetica, Arial, sans-serif; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-style: initial; text-decoration-color: initial;"><span md-inline="plain" class="md-plain" style="box-sizing: border-box;">In this lab, you are required to create a simple program to control a 7-segment display to show a decimal number (0~9) that increases by pressing a push-button.</span></p><h3 cid="n8" mdtype="heading" class="md-end-block md-heading" style="box-sizing: border-box; break-after: avoid-page; break-inside: avoid; orphans: 4; font-size: 1.5em; margin-top: 1rem; margin-bottom: 1rem; position: relative; font-weight: bold; line-height: 1.43; cursor: text; white-space: pre-wrap; color: rgb(51, 51, 51); font-family: &quot;Open Sans&quot;, &quot;Clear Sans&quot;, &quot;Helvetica Neue&quot;, Helvetica, Arial, sans-serif; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-style: initial; text-decoration-color: initial;"><span md-inline="plain" class="md-plain" style="box-sizing: border-box;">i. Requirement</span></h3><p cid="n9" mdtype="paragraph" class="md-end-block md-p" style="box-sizing: border-box; line-height: inherit; orphans: 4; margin: 0.8em 0px; white-space: pre-wrap; position: relative; color: rgb(51, 51, 51); font-family: &quot;Open Sans&quot;, &quot;Clear Sans&quot;, &quot;Helvetica Neue&quot;, Helvetica, Arial, sans-serif; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-style: initial; text-decoration-color: initial;"><span md-inline="strong" class="md-pair-s " style="box-sizing: border-box;"><strong style="box-sizing: border-box;"><span md-inline="plain" class="md-plain" style="box-sizing: border-box;">Hardware</span></strong></span></p><ul class="ul-list" cid="n10" mdtype="list" data-mark="-" style="box-sizing: border-box; margin: 0.8em 0px; padding-left: 30px; position: relative; color: rgb(51, 51, 51); font-family: &quot;Open Sans&quot;, &quot;Clear Sans&quot;, &quot;Helvetica Neue&quot;, Helvetica, Arial, sans-serif; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-style: initial; text-decoration-color: initial;"><li class="md-list-item" cid="n11" mdtype="list_item" style="box-sizing: border-box; margin: 0px; position: relative;"><p cid="n12" mdtype="paragraph" class="md-end-block md-p" style="box-sizing: border-box; line-height: inherit; orphans: 4; margin: 0px 0px 0.5rem; white-space: pre-wrap; position: relative;"><span md-inline="plain" class="md-plain" style="box-sizing: border-box;">MCU</span></p><ul class="ul-list" cid="n13" mdtype="list" data-mark="-" style="box-sizing: border-box; margin: 0px; padding-left: 30px; position: relative;"><li class="md-list-item" cid="n14" mdtype="list_item" style="box-sizing: border-box; margin: 0px; position: relative;"><p cid="n15" mdtype="paragraph" class="md-end-block md-p" style="box-sizing: border-box; line-height: inherit; orphans: 4; margin: 0px 0px 0.5rem; white-space: pre-wrap; position: relative;"><span md-inline="plain" class="md-plain" style="box-sizing: border-box;">NUCLEO-F411RE</span></p></li></ul></li><li class="md-list-item" cid="n16" mdtype="list_item" style="box-sizing: border-box; margin: 0px; position: relative;"><p cid="n17" mdtype="paragraph" class="md-end-block md-p" style="box-sizing: border-box; line-height: inherit; orphans: 4; margin: 0px 0px 0.5rem; white-space: pre-wrap; position: relative;"><span md-inline="plain" class="md-plain" style="box-sizing: border-box;">Actuator/Sensor/Others:</span></p><ul class="ul-list" cid="n18" mdtype="list" data-mark="-" style="box-sizing: border-box; margin: 0px; padding-left: 30px; position: relative;"><li class="md-list-item" cid="n19" mdtype="list_item" style="box-sizing: border-box; margin: 0px; position: relative;"><p cid="n20" mdtype="paragraph" class="md-end-block md-p" style="box-sizing: border-box; line-height: inherit; orphans: 4; margin: 0px 0px 0.5rem; white-space: pre-wrap; position: relative;"><span md-inline="plain" class="md-plain" style="box-sizing: border-box;">7-segment display(5101ASR)</span></p></li><li class="md-list-item" cid="n21" mdtype="list_item" style="box-sizing: border-box; margin: 0px; position: relative;"><p cid="n22" mdtype="paragraph" class="md-end-block md-p" style="box-sizing: border-box; line-height: inherit; orphans: 4; margin: 0px 0px 0.5rem; white-space: pre-wrap; position: relative;"><span md-inline="plain" class="md-plain" style="box-sizing: border-box;">Array resistor (330 ohm)</span></p></li><li class="md-list-item" cid="n23" mdtype="list_item" style="box-sizing: border-box; margin: 0px; position: relative;"><p cid="n24" mdtype="paragraph" class="md-end-block md-p" style="box-sizing: border-box; line-height: inherit; orphans: 4; margin: 0px 0px 0.5rem; white-space: pre-wrap; position: relative;"><span md-inline="plain" class="md-plain" style="box-sizing: border-box;">breadboard</span></p></li></ul></li></ul><p cid="n25" mdtype="paragraph" class="md-end-block md-p" style="box-sizing: border-box; line-height: inherit; orphans: 4; margin: 0.8em 0px; white-space: pre-wrap; position: relative; color: rgb(51, 51, 51); font-family: &quot;Open Sans&quot;, &quot;Clear Sans&quot;, &quot;Helvetica Neue&quot;, Helvetica, Arial, sans-serif; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-style: initial; text-decoration-color: initial;"><span md-inline="strong" class="md-pair-s " style="box-sizing: border-box;"><strong style="box-sizing: border-box;"><span md-inline="plain" class="md-plain" style="box-sizing: border-box;">Software</span></strong></span></p><ul class="ul-list" cid="n26" mdtype="list" data-mark="-" style="box-sizing: border-box; margin: 0.8em 0px; padding-left: 30px; position: relative; color: rgb(51, 51, 51); font-family: &quot;Open Sans&quot;, &quot;Clear Sans&quot;, &quot;Helvetica Neue&quot;, Helvetica, Arial, sans-serif; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-style: initial; text-decoration-color: initial;"><li class="md-list-item" cid="n27" mdtype="list_item" style="box-sizing: border-box; margin: 0px; position: relative;"><p cid="n28" mdtype="paragraph" class="md-end-block md-p" style="box-sizing: border-box; line-height: inherit; orphans: 4; margin: 0px 0px 0.5rem; white-space: pre-wrap; position: relative;"><span md-inline="plain" class="md-plain" style="box-sizing: border-box;">IDE: Clion(with PlatformIO core plugin)</span><span md-inline="softbreak" class="md-softbreak" style="box-sizing: border-box;">
</span><span md-inline="plain" class="md-plain" style="box-sizing: border-box;">Library: STM32Cube library package(Official), EC_HAL library</span><span md-inline="softbreak" class="md-softbreak" style="box-sizing: border-box;">
</span><span md-inline="plain" class="md-plain" style="box-sizing: border-box;">Compiler: GNU Arm Embedded Toolchain</span><span md-inline="softbreak" class="md-softbreak" style="box-sizing: border-box;">
</span><span md-inline="plain" class="md-plain" style="box-sizing: border-box;">Debugger: ST-Link</span></p></li></ul><h3 cid="n29" mdtype="heading" class="md-end-block md-heading" style="box-sizing: border-box; break-after: avoid-page; break-inside: avoid; orphans: 4; font-size: 1.5em; margin-top: 1rem; margin-bottom: 1rem; position: relative; font-weight: bold; line-height: 1.43; cursor: text; white-space: pre-wrap; color: rgb(51, 51, 51); font-family: &quot;Open Sans&quot;, &quot;Clear Sans&quot;, &quot;Helvetica Neue&quot;, Helvetica, Arial, sans-serif; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-style: initial; text-decoration-color: initial;"><span md-inline="plain" class="md-plain" style="box-sizing: border-box;">ii. Exercise</span></h3><figure class="md-table-fig" cid="n30" mdtype="table" style="box-sizing: border-box; margin: 1.2em 0px; overflow-x: auto; max-width: calc(100% + 16px); padding: 0px; cursor: default; color: rgb(51, 51, 51); font-family: &quot;Open Sans&quot;, &quot;Clear Sans&quot;, &quot;Helvetica Neue&quot;, Helvetica, Arial, sans-serif; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-style: initial; text-decoration-color: initial;">

Port/ Pin | Description | Register Setting
-- | -- | --
Port A Pin 5 | Clear Pin5 mode | GPIOA->MODER &=~(3<<(5*2))
Port A Pin 5 | Set Pin5 mode = Output | GPIOA->MODER \|= (1<<5*2)
Port A Pin 6 | Clear Pin6 mode | GPIOA->MODER &=~ ~(3<<(6*2))
Port A Pin 6 | Set Pin6 mode = Output | GPIOA->MODER \|= (1<<6*2)
Port A Pin Y | Clear PinY mode | GPIOA->MODER &=~(3<<(Y*2))
Port A Pin Y | Set PinY mode = Output | GPIOA->MODER \|= 1<<(Y*2)
Port A Pin 5~9 | Clear Pin5~9 mode | GPIOA->MODER &=~(0x3FF<<(5*2))
  | Set Pin5~9 mode = Output | GPIOA->MODER \|=  (0x155<<(5*2))
Port X Pin Y | Clear Pin Y mode | GPIOX->MODER &=~(3<<(Y*2))
  | Set Pin Y mode = Output | GPIOX->MODER \|= (1<<(Y*2)
Port A Pin 5 | Set Pin5 otype=push-pull | GPIOA->OTYPER \|= (0<<5)
Port A Pin Y | Set PinY otype=push-pull | GPIOA-> OTYPER \|= (0<<Y)
Port A Pin 5 | Set Pin5 ospeed=Fast | GPIOA->OSPEEDR \|= (2<<(5*2))
Port A Pin Y | Set PinY ospeed=Fast | GPIOA-> OSPEEDR \|=(2<<(Y*2))
Port A Pin 5 | Set Pin5 PUPD=no pullup/down | GPIOA->PUPDR \|= (0<<(5*2))
Port A Pin Y | Set PinY PUPD=no pullup/down | GPIOA->PUPDR \|= (0<<(Y*2))

</figure><h3 cid="n219" mdtype="heading" class="md-end-block md-heading" style="box-sizing: border-box; break-after: avoid-page; break-inside: avoid; orphans: 4; font-size: 1.5em; margin-top: 1rem; margin-bottom: 1rem; position: relative; font-weight: bold; line-height: 1.43; cursor: text; white-space: pre-wrap; color: rgb(51, 51, 51); font-family: &quot;Open Sans&quot;, &quot;Clear Sans&quot;, &quot;Helvetica Neue&quot;, Helvetica, Arial, sans-serif; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-style: initial; text-decoration-color: initial;"><span md-inline="plain" class="md-plain" style="box-sizing: border-box;">iv. Code</span></h3><pre spellcheck="false" class="md-fences md-end-block ty-contain-cm modeLoaded" lang="c" cid="n220" mdtype="fences" style="box-sizing: border-box; overflow: visible; font-family: var(--monospace); font-size: 0.9em; display: block; break-inside: avoid; text-align: left; white-space: normal; background-image: inherit; background-position: inherit; background-size: inherit; background-repeat: inherit; background-attachment: inherit; background-origin: inherit; background-clip: inherit; background-color: rgb(248, 248, 248); position: relative !important; border: 1px solid rgb(231, 234, 237); border-radius: 3px; padding: 8px 4px 6px; margin-bottom: 15px; margin-top: 15px; width: inherit; color: rgb(51, 51, 51); font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-style: initial; text-decoration-color: initial;"><span role="presentation" style="box-sizing: border-box; padding-right: 0.1px;"><span class="cm-variable" style="box-sizing: border-box; color: rgb(0, 0, 0);">State_P2</span> <span class="cm-variable" style="box-sizing: border-box; color: rgb(0, 0, 0);">FSM_D</span>[<span class="cm-number" style="box-sizing: border-box; color: rgb(17, 102, 68);">10</span>] <span class="cm-operator" style="box-sizing: border-box; color: rgb(152, 26, 26);">=</span> {</span><br><span role="presentation" style="box-sizing: border-box; padding-right: 0.1px;"> &nbsp; &nbsp; &nbsp;  {{<span class="cm-variable" style="box-sizing: border-box; color: rgb(0, 0, 0);">S1</span>, <span class="cm-variable" style="box-sizing: border-box; color: rgb(0, 0, 0);">S0</span>}, {<span class="cm-number" style="box-sizing: border-box; color: rgb(17, 102, 68);">0</span>,<span class="cm-number" style="box-sizing: border-box; color: rgb(17, 102, 68);">0</span>,<span class="cm-number" style="box-sizing: border-box; color: rgb(17, 102, 68);">0</span>,<span class="cm-number" style="box-sizing: border-box; color: rgb(17, 102, 68);">0</span>}}, &nbsp; &nbsp;<span class="cm-comment" style="box-sizing: border-box; color: rgb(170, 85, 0);">// 0</span></span><br><span role="presentation" style="box-sizing: border-box; padding-right: 0.1px;"> &nbsp; &nbsp; &nbsp;  {{<span class="cm-variable" style="box-sizing: border-box; color: rgb(0, 0, 0);">S2</span>, <span class="cm-variable" style="box-sizing: border-box; color: rgb(0, 0, 0);">S1</span>}, {<span class="cm-number" style="box-sizing: border-box; color: rgb(17, 102, 68);">0</span>,<span class="cm-number" style="box-sizing: border-box; color: rgb(17, 102, 68);">0</span>,<span class="cm-number" style="box-sizing: border-box; color: rgb(17, 102, 68);">0</span>,<span class="cm-number" style="box-sizing: border-box; color: rgb(17, 102, 68);">1</span>,}}, &nbsp; &nbsp;<span class="cm-comment" style="box-sizing: border-box; color: rgb(170, 85, 0);">// 1</span></span><br><span role="presentation" style="box-sizing: border-box; padding-right: 0.1px;"> &nbsp; &nbsp; &nbsp;  {{<span class="cm-variable" style="box-sizing: border-box; color: rgb(0, 0, 0);">S3</span>, <span class="cm-variable" style="box-sizing: border-box; color: rgb(0, 0, 0);">S2</span>}, {<span class="cm-number" style="box-sizing: border-box; color: rgb(17, 102, 68);">0</span>,<span class="cm-number" style="box-sizing: border-box; color: rgb(17, 102, 68);">0</span>,<span class="cm-number" style="box-sizing: border-box; color: rgb(17, 102, 68);">1</span>,<span class="cm-number" style="box-sizing: border-box; color: rgb(17, 102, 68);">0</span>,}}, &nbsp; &nbsp;<span class="cm-comment" style="box-sizing: border-box; color: rgb(170, 85, 0);">// 2</span></span><br><span role="presentation" style="box-sizing: border-box; padding-right: 0.1px;"> &nbsp; &nbsp; &nbsp;  {{<span class="cm-variable" style="box-sizing: border-box; color: rgb(0, 0, 0);">S4</span>, <span class="cm-variable" style="box-sizing: border-box; color: rgb(0, 0, 0);">S3</span>}, {<span class="cm-number" style="box-sizing: border-box; color: rgb(17, 102, 68);">0</span>,<span class="cm-number" style="box-sizing: border-box; color: rgb(17, 102, 68);">0</span>,<span class="cm-number" style="box-sizing: border-box; color: rgb(17, 102, 68);">1</span>,<span class="cm-number" style="box-sizing: border-box; color: rgb(17, 102, 68);">1</span>,}}, &nbsp; &nbsp;<span class="cm-comment" style="box-sizing: border-box; color: rgb(170, 85, 0);">// 3</span></span><br><span role="presentation" style="box-sizing: border-box; padding-right: 0.1px;"> &nbsp; &nbsp; &nbsp;  {{<span class="cm-variable" style="box-sizing: border-box; color: rgb(0, 0, 0);">S5</span>, <span class="cm-variable" style="box-sizing: border-box; color: rgb(0, 0, 0);">S4</span>}, {<span class="cm-number" style="box-sizing: border-box; color: rgb(17, 102, 68);">0</span>,<span class="cm-number" style="box-sizing: border-box; color: rgb(17, 102, 68);">1</span>,<span class="cm-number" style="box-sizing: border-box; color: rgb(17, 102, 68);">0</span>,<span class="cm-number" style="box-sizing: border-box; color: rgb(17, 102, 68);">0</span>,}}, &nbsp; &nbsp;<span class="cm-comment" style="box-sizing: border-box; color: rgb(170, 85, 0);">// 4</span></span><br><span role="presentation" style="box-sizing: border-box; padding-right: 0.1px;"> &nbsp; &nbsp; &nbsp;  {{<span class="cm-variable" style="box-sizing: border-box; color: rgb(0, 0, 0);">S6</span>, <span class="cm-variable" style="box-sizing: border-box; color: rgb(0, 0, 0);">S5</span>}, {<span class="cm-number" style="box-sizing: border-box; color: rgb(17, 102, 68);">0</span>,<span class="cm-number" style="box-sizing: border-box; color: rgb(17, 102, 68);">1</span>,<span class="cm-number" style="box-sizing: border-box; color: rgb(17, 102, 68);">0</span>,<span class="cm-number" style="box-sizing: border-box; color: rgb(17, 102, 68);">1</span>,}}, &nbsp; &nbsp;<span class="cm-comment" style="box-sizing: border-box; color: rgb(170, 85, 0);">// 5</span></span><br><span role="presentation" style="box-sizing: border-box; padding-right: 0.1px;"> &nbsp; &nbsp; &nbsp;  {{<span class="cm-variable" style="box-sizing: border-box; color: rgb(0, 0, 0);">S7</span>, <span class="cm-variable" style="box-sizing: border-box; color: rgb(0, 0, 0);">S6</span>}, {<span class="cm-number" style="box-sizing: border-box; color: rgb(17, 102, 68);">0</span>,<span class="cm-number" style="box-sizing: border-box; color: rgb(17, 102, 68);">1</span>,<span class="cm-number" style="box-sizing: border-box; color: rgb(17, 102, 68);">1</span>,<span class="cm-number" style="box-sizing: border-box; color: rgb(17, 102, 68);">0</span>,}}, &nbsp; &nbsp;<span class="cm-comment" style="box-sizing: border-box; color: rgb(170, 85, 0);">// 6</span></span><br><span role="presentation" style="box-sizing: border-box; padding-right: 0.1px;"> &nbsp; &nbsp; &nbsp;  {{<span class="cm-variable" style="box-sizing: border-box; color: rgb(0, 0, 0);">S8</span>, <span class="cm-variable" style="box-sizing: border-box; color: rgb(0, 0, 0);">S7</span>}, {<span class="cm-number" style="box-sizing: border-box; color: rgb(17, 102, 68);">0</span>,<span class="cm-number" style="box-sizing: border-box; color: rgb(17, 102, 68);">1</span>,<span class="cm-number" style="box-sizing: border-box; color: rgb(17, 102, 68);">1</span>,<span class="cm-number" style="box-sizing: border-box; color: rgb(17, 102, 68);">1</span>,}}, &nbsp; &nbsp;<span class="cm-comment" style="box-sizing: border-box; color: rgb(170, 85, 0);">// 7</span></span><br><span role="presentation" style="box-sizing: border-box; padding-right: 0.1px;"> &nbsp; &nbsp; &nbsp;  {{<span class="cm-variable" style="box-sizing: border-box; color: rgb(0, 0, 0);">S9</span>, <span class="cm-variable" style="box-sizing: border-box; color: rgb(0, 0, 0);">S8</span>}, {<span class="cm-number" style="box-sizing: border-box; color: rgb(17, 102, 68);">1</span>,<span class="cm-number" style="box-sizing: border-box; color: rgb(17, 102, 68);">0</span>,<span class="cm-number" style="box-sizing: border-box; color: rgb(17, 102, 68);">0</span>,<span class="cm-number" style="box-sizing: border-box; color: rgb(17, 102, 68);">0</span>,}}, &nbsp; &nbsp;<span class="cm-comment" style="box-sizing: border-box; color: rgb(170, 85, 0);">// 8</span></span><br><span role="presentation" style="box-sizing: border-box; padding-right: 0.1px;"> &nbsp; &nbsp; &nbsp;  {{<span class="cm-variable" style="box-sizing: border-box; color: rgb(0, 0, 0);">S0</span>, <span class="cm-variable" style="box-sizing: border-box; color: rgb(0, 0, 0);">S9</span>}, {<span class="cm-number" style="box-sizing: border-box; color: rgb(17, 102, 68);">1</span>,<span class="cm-number" style="box-sizing: border-box; color: rgb(17, 102, 68);">0</span>,<span class="cm-number" style="box-sizing: border-box; color: rgb(17, 102, 68);">0</span>,<span class="cm-number" style="box-sizing: border-box; color: rgb(17, 102, 68);">1</span>,}} &nbsp; &nbsp; <span class="cm-comment" style="box-sizing: border-box; color: rgb(170, 85, 0);">// 9</span></span><br><span role="presentation" style="box-sizing: border-box; padding-right: 0.1px;"><span cm-text="" style="box-sizing: border-box;">​</span></span><br><span role="presentation" style="box-sizing: border-box; padding-right: 0.1px;">};</span></pre><p cid="n221" mdtype="paragraph" class="md-end-block md-p" style="box-sizing: border-box; line-height: inherit; orphans: 4; margin: 0.8em 0px; white-space: pre-wrap; position: relative; color: rgb(51, 51, 51); font-family: &quot;Open Sans&quot;, &quot;Clear Sans&quot;, &quot;Helvetica Neue&quot;, Helvetica, Arial, sans-serif; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-style: initial; text-decoration-color: initial;"><span md-inline="plain" class="md-plain" style="box-sizing: border-box;">The above FSM graph was implemented as a structure. And this was called from the header file below.</span></p><pre spellcheck="false" class="md-fences md-end-block ty-contain-cm modeLoaded" lang="c" cid="n222" mdtype="fences" style="box-sizing: border-box; overflow: visible; font-family: var(--monospace); font-size: 0.9em; display: block; break-inside: avoid; text-align: left; white-space: normal; background-image: inherit; background-position: inherit; background-size: inherit; background-repeat: inherit; background-attachment: inherit; background-origin: inherit; background-clip: inherit; background-color: rgb(248, 248, 248); position: relative !important; border: 1px solid rgb(231, 234, 237); border-radius: 3px; padding: 8px 4px 6px; margin-bottom: 15px; margin-top: 15px; width: inherit; color: rgb(51, 51, 51); font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-style: initial; text-decoration-color: initial;"><span role="presentation" style="box-sizing: border-box; padding-right: 0.1px;"><span class="cm-comment" style="box-sizing: border-box; color: rgb(170, 85, 0);">// GPIO.h</span></span><br><span role="presentation" style="box-sizing: border-box; padding-right: 0.1px;"><span class="cm-keyword" style="box-sizing: border-box; color: rgb(119, 0, 136);">typedef</span> <span class="cm-keyword" style="box-sizing: border-box; color: rgb(119, 0, 136);">struct</span>{</span><br><span role="presentation" style="box-sizing: border-box; padding-right: 0.1px;"> &nbsp; &nbsp;<span class="cm-variable-3" style="box-sizing: border-box; color: rgb(0, 136, 85);">unsigned</span> <span class="cm-variable-3" style="box-sizing: border-box; color: rgb(0, 136, 85);">int</span> <span class="cm-variable" style="box-sizing: border-box; color: rgb(0, 0, 0);">next</span>[<span class="cm-number" style="box-sizing: border-box; color: rgb(17, 102, 68);">2</span>];</span><br><span role="presentation" style="box-sizing: border-box; padding-right: 0.1px;"> &nbsp; &nbsp;<span class="cm-variable-3" style="box-sizing: border-box; color: rgb(0, 136, 85);">unsigned</span> <span class="cm-variable-3" style="box-sizing: border-box; color: rgb(0, 136, 85);">int</span> <span class="cm-variable" style="box-sizing: border-box; color: rgb(0, 0, 0);">out</span>[<span class="cm-number" style="box-sizing: border-box; color: rgb(17, 102, 68);">4</span>];</span><br><span role="presentation" style="box-sizing: border-box; padding-right: 0.1px;">} <span class="cm-variable" style="box-sizing: border-box; color: rgb(0, 0, 0);">State_P2</span>;</span><br><span role="presentation" style="box-sizing: border-box; padding-right: 0.1px;"><span cm-text="" style="box-sizing: border-box;">​</span></span><br><span role="presentation" class="cm-tab-wrap-hack" style="box-sizing: border-box; padding-right: 0.1px;"><span class="cm-keyword" style="box-sizing: border-box; color: rgb(119, 0, 136);">extern</span> <span class="cm-variable" style="box-sizing: border-box; color: rgb(0, 0, 0);">State_P2</span> <span class="cm-variable" style="box-sizing: border-box; color: rgb(0, 0, 0);">FSM_D</span>[<span class="cm-number" style="box-sizing: border-box; color: rgb(17, 102, 68);">10</span>];<span class="cm-tab" role="presentation" cm-text="	" style="box-sizing: border-box; font-family: var(--monospace); position: relative; display: inline-block;">  </span></span><br><span role="presentation" style="box-sizing: border-box; padding-right: 0.1px;"><span class="cm-comment" style="box-sizing: border-box; color: rgb(170, 85, 0);">// {{next_state}, {D,C,B,A}}  FSM[state].next[Button_input]</span></span></pre><pre spellcheck="false" class="md-fences mock-cm md-end-block" lang="c" cid="n223" mdtype="fences" style="box-sizing: border-box; overflow: visible; font-family: var(--monospace); font-size: 0.9em; display: block; break-inside: avoid; text-align: left; white-space: pre-wrap; background-image: inherit; background-position: inherit; background-size: inherit; background-repeat: inherit; background-attachment: inherit; background-origin: inherit; background-clip: inherit; background-color: rgb(248, 248, 248); position: relative !important; border: 1px solid rgb(231, 234, 237); border-radius: 3px; padding: 8px 4px 6px; margin-bottom: 15px; margin-top: 15px; width: inherit; color: rgb(51, 51, 51); font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-style: initial; text-decoration-color: initial;">void sevensegment_display_init(void){
    RCC_HSI_init();

    GPIO_init(GPIOA, pin_D, OUTPUT);
    GPIO_init(GPIOB, pin_C, OUTPUT);
    GPIO_init(GPIOC, pin_B, OUTPUT);
    GPIO_init(GPIOA, pin_A, OUTPUT);

    GPIO_otype(GPIOA, pin_D, EC_PUSH_PULL);
    GPIO_otype(GPIOB, pin_C, EC_PUSH_PULL);
    GPIO_otype(GPIOC, pin_B, EC_PUSH_PULL);
    GPIO_otype(GPIOA, pin_A, EC_PUSH_PULL);

    GPIO_pupd(GPIOA, pin_D, EC_NONE);
    GPIO_pupd(GPIOB, pin_C, EC_NONE);
    GPIO_pupd(GPIOC, pin_B, EC_NONE);
    GPIO_pupd(GPIOA, pin_A, EC_NONE);

    GPIO_ospeed(GPIOA, pin_D, EC_MEDIUM);
    GPIO_ospeed(GPIOB, pin_C, EC_MEDIUM);
    GPIO_ospeed(GPIOC, pin_B, EC_MEDIUM);
    GPIO_ospeed(GPIOA, pin_A, EC_MEDIUM);
}</pre><p cid="n224" mdtype="paragraph" class="md-end-block md-p" style="box-sizing: border-box; line-height: inherit; orphans: 4; margin: 0.8em 0px; white-space: pre-wrap; position: relative; color: rgb(51, 51, 51); font-family: &quot;Open Sans&quot;, &quot;Clear Sans&quot;, &quot;Helvetica Neue&quot;, Helvetica, Arial, sans-serif; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-style: initial; text-decoration-color: initial;"><span md-inline="plain" class="md-plain" style="box-sizing: border-box;">It initialize the GPIO pins</span></p><pre spellcheck="false" class="md-fences mock-cm md-end-block" lang="c" cid="n225" mdtype="fences" style="box-sizing: border-box; overflow: visible; font-family: var(--monospace); font-size: 0.9em; display: block; break-inside: avoid; text-align: left; white-space: pre-wrap; background-image: inherit; background-position: inherit; background-size: inherit; background-repeat: inherit; background-attachment: inherit; background-origin: inherit; background-clip: inherit; background-color: rgb(248, 248, 248); position: relative !important; border: 1px solid rgb(231, 234, 237); border-radius: 3px; padding: 8px 4px 6px; margin-bottom: 15px; margin-top: 15px; width: inherit; color: rgb(51, 51, 51); font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-style: initial; text-decoration-color: initial;">void sevensegment_display(uint8_t  state){
    unsigned int D, C, B, A;

    D = FSM_D[state].out[0];
    C = FSM_D[state].out[1];
    B = FSM_D[state].out[2];
    A = FSM_D[state].out[3];

    GPIO_write(GPIOA, pin_c, D);
    GPIO_write(GPIOB, pin_d, C);
    GPIO_write(GPIOC, pin_e, B);
    GPIO_write(GPIOA, pin_f, A);

}</pre><p cid="n226" mdtype="paragraph" class="md-end-block md-p" style="box-sizing: border-box; line-height: inherit; orphans: 4; margin: 0.8em 0px; white-space: pre-wrap; position: relative; color: rgb(51, 51, 51); font-family: &quot;Open Sans&quot;, &quot;Clear Sans&quot;, &quot;Helvetica Neue&quot;, Helvetica, Arial, sans-serif; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-style: initial; text-decoration-color: initial;"><span md-inline="plain" class="md-plain" style="box-sizing: border-box;">The function "sevensegment_display()" takes the output corresponding to the input state from the FSM_D structure and outputs it to the LED.</span></p><h2 cid="n227" mdtype="heading" class="md-end-block md-heading" style="box-sizing: border-box; break-after: avoid-page; break-inside: avoid; orphans: 4; font-size: 1.75em; margin-top: 1rem; margin-bottom: 1rem; position: relative; font-weight: bold; line-height: 1.225; cursor: text; border-bottom: 1px solid rgb(238, 238, 238); white-space: pre-wrap; color: rgb(51, 51, 51); font-family: &quot;Open Sans&quot;, &quot;Clear Sans&quot;, &quot;Helvetica Neue&quot;, Helvetica, Arial, sans-serif; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-style: initial; text-decoration-color: initial;"><span md-inline="plain" class="md-plain" style="box-sizing: border-box;">IV. Reference</span></h2><p cid="n228" mdtype="paragraph" class="md-end-block md-p md-focus" style="box-sizing: border-box; line-height: inherit; orphans: 4; margin: 0.8em 0px; white-space: pre-wrap; position: relative; color: rgb(51, 51, 51); font-family: &quot;Open Sans&quot;, &quot;Clear Sans&quot;, &quot;Helvetica Neue&quot;, Helvetica, Arial, sans-serif; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-style: initial; text-decoration-color: initial;"><span md-inline="url" class="md-link md-pair-s md-expand" spellcheck="false" style="box-sizing: border-box; word-break: break-all;"><a href="https://ykkim.gitbook.io/ec/ec-course/lab/lab-gpio-digital-inout-7segment" style="box-sizing: border-box; cursor: pointer; color: rgb(65, 131, 196); -webkit-user-drag: none;">https://ykkim.gitbook.io/ec/ec-course/lab/lab-gpio-digital-inout-7segment</a></span></p><!--EndFragment-->
</body>
</html># [LAB#3] GPIO Digital InOut 7-segment

**Date: Dec.6.2023**

**Author: 21900416 Gyeonheal An**

**Github: https://github.com/AnGyeonheal/Embedded_Control**

**Demo Video: **https://www.youtube.com/watch?v=A_POSQJDsKc&ab_channel=%ED%95%9C%EB%8F%99%EB%8C%80%ED%95%99%EA%B5%90%EC%95%88%EA%B2%AC%ED%9E%90

## I. Introduction

In this lab, you are required to create a simple program to control a 7-segment display to show a decimal number (0~9) that increases by pressing a push-button.

### i. Requirement

**Hardware**

- MCU

  - NUCLEO-F411RE

- Actuator/Sensor/Others:

  - 7-segment display(5101ASR)

  - Array resistor (330 ohm)

  - breadboard

**Software**

- IDE: Clion(with PlatformIO core plugin)
  Library: STM32Cube library package(Official), EC_HAL library
  Compiler: GNU Arm Embedded Toolchain
  Debugger: ST-Link

### ii. Exercise

| Port/ Pin      | Description                  | Register Setting                 |
| -------------- | ---------------------------- | -------------------------------- |
| Port A Pin 5   | Clear Pin5 mode              | GPIOA->MODER &=~(3<<(5*2))       |
| Port A Pin 5   | Set Pin5 mode = Output       | GPIOA->MODER \|= (1<<5*2)        |
| Port A Pin 6   | Clear Pin6 mode              | GPIOA->MODER &=~ ~(3<<(6*2))     |
| Port A Pin 6   | Set Pin6 mode = Output       | GPIOA->MODER \|= (1<<6*2)        |
| Port A Pin Y   | Clear PinY mode              | GPIOA->MODER &=~(3<<(Y*2))       |
| Port A Pin Y   | Set PinY mode = Output       | GPIOA->MODER \|= 1<<(Y*2)        |
| Port A Pin 5~9 | Clear Pin5~9 mode            | GPIOA->MODER &=~(0x3FF<<(5*2))   |
|                | Set Pin5~9 mode = Output     | GPIOA->MODER \|=  (0x155<<(5*2)) |
| Port X Pin Y   | Clear Pin Y mode             | GPIOX->MODER &=~(3<<(Y*2))       |
|                | Set Pin Y mode = Output      | GPIOX->MODER \|= (1<<(Y*2)       |
| Port A Pin 5   | Set Pin5 otype=push-pull     | GPIOA->OTYPER \|= (0<<5)         |
| Port A Pin Y   | Set PinY otype=push-pull     | GPIOA-> OTYPER \|= (0<<Y)        |
| Port A Pin 5   | Set Pin5 ospeed=Fast         | GPIOA->OSPEEDR \|= (2<<(5*2))    |
| Port A Pin Y   | Set PinY ospeed=Fast         | GPIOA-> OSPEEDR \|=(2<<(Y*2))    |
| Port A Pin 5   | Set Pin5 PUPD=no pullup/down | GPIOA->PUPDR \|= (0<<(5*2))      |
| Port A Pin Y   | Set PinY PUPD=no pullup/down | GPIOA->PUPDR \|= (0<<(Y*2))      |

## II. Problem 1: Connecting 7-Segment Display

### i. Procedure

The popular BCD 7-segment decoder chips are **74LS47 and CD4511**.

Instead of using the decoder chip, we are going to make the 7-segment decoder with the MCU programming.

![img](https://424033796-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F-MgmrEstOHxu62gXxq1t%2Fuploads%2FLmve9mRzHASR1OoYT0XN%2Fimage.png?alt=media&token=58563137-cbc7-432c-981c-7f93b3b68329)

Connect the common anode 7-segment with the given array resistors.

Apply VCC and GND to the 7-segment display.

Apply 'H' to any 7-segment pin 'a'~'g' and observe if that LED is turned on or off

- example: Set 'H' on PA5 of MCU and connect to 'a' of the 7-segment.

### ii. Connection Diagram

![image](https://github.com/AnGyeonheal/Embedded_Control_GH/assets/118132313/4d21c291-ccd9-4616-877f-f42c7c4ada23)

### iii. Discussion

1. **Draw the truth table for the BCD 7-segment decoder with the 4-bit input.**

   <img src="https://github.com/AnGyeonheal/Embedded_Control_GH/assets/118132313/4c678abb-2399-4db5-8075-d691d5e4b589" alt="image" style="zoom: 67%;" />

2. **What are the common cathode and common anode of 7-segment display?**

   ![image](https://github.com/AnGyeonheal/Embedded_Control_GH/assets/118132313/01e207e7-f01c-4259-8d5a-d166867bf587)

   Common cathode 7-segment display

   - In a common cathode display, all the cathodes (negative terminals) of the LED segments are connected together and shared as a common connection.
   - The anodes (positive terminals) of each segment are connected to individual pins or lines.
   - To light up a particular segment in a common cathode display, you apply a positive voltage (typically 5V or 3.3V) to the anode of that segment while grounding the common cathode.
   - When we ground the common cathode, the LED segments with a positive voltage on their anodes will light up, displaying the desired character.

   Common anode 7-Segment display

   - In a common anode display, all the anodes (positive terminals) of the LED segments are connected together and shared as a common connection.
   - The cathodes (negative terminals) of each segment are connected to individual pins or lines.
   - To light up a particular segment in a common anode display, you apply ground (0V) to the cathode of that segment while applying a positive voltage (typically 5V or 3.3V) to the common anode.
   - When we apply a positive voltage to the common anode, the LED segments with their cathodes grounded will light up, displaying the desired character.

3. **Does the LED of a 7-segment display (common anode) pin turn ON when 'HIGH' is given to the LED pin from the MCU?**

   No. It turn ON when 'LOW' is given to the LED pin for MCU

## III. Problem 2: Display 0~9 with button press

### i. Procedure

1. Create a new project under the directory `\repos\EC\LAB\LAB_GPIO_7segment`

2. Include your updated library in `\repos\EC\lib\` to your project.

- **ecGPIO.h, ecGPIO.c**

- **ecRCC.h, ecRCC.c**

3. Declare and Define the following functions in your library

**ecGPIO.h**

```c
void seven_segment_init(void); 
void sevensegment_decoder(uint8_t  num);
```

- First, check if every number, 0 to 9, can be displayed properly
- Then, create a code to display the number from 0 to 9 with each button press. After the number '9', it should start from '0' again.

### ii. Configuration

| Digital In for Button (B1) | Digital Out for 7-Segment                                    |
| :------------------------- | :----------------------------------------------------------- |
| Digital In                 | Digital Out                                                  |
| PC13                       | PA5, PA6, PA7, PB6, PC7, PA9, PA8, PB10 ('a'~'h', respectively) |
| PULL-UP                    | Push-Pull, No Pull-up-Pull-down, Medium Speed                |

### iii. Code

**main.c**

```c
/*----------------------------------------------------------------\
@ Embedded Controller by Young-Keun Kim - Handong Global University
Author           : Gyeonheal An
Created          : 05-03-2021
Modified         : 10-03-2023
Language/ver     : C++ in Keil uVision

Description      : LAB_GPIO_7segment
/----------------------------------------------------------------*/

#include "stm32f4xx.h"
#include "ecRCC.h"
#include "ecGPIO.h"

unsigned char state = S0;
unsigned  char next_state = S0;
unsigned int input = 1;

void setup(void);

int main(void) {
    int delay=0;

	// Initialization --------------------------------------------------------
	setup();
    //------------------------ problem 2 ------------------------
    seven_segment_decode(S0);
    GPIO_write(GPIOB, pin_dp, HIGH);      // DP

    //------------------------ problem 3 ------------------------
    // sevensegment_display(S0);

	// Infinite Loop ----------------------------------------------------------
	while(1){

        if((GPIO_read(GPIOC, BUTTON_PIN) == 0) && (delay > 100000)){
            input = 0;
            next_state = FSM[state].next[input];
            state = next_state;
            // ---------------- problem 2 ----------------
            seven_segment_decode(state);
            // ---------------- problem 3 ----------------
            // sevensegment_display(state);

            delay = 0;
            input = 1;
        }
        delay++;
	}
}

void setup(void)
{
    RCC_HSI_init();
    GPIO_init(GPIOC, BUTTON_PIN, INPUT);  // calls RCC_GPIOC_enable()
    GPIO_pupd(GPIOC, BUTTON_PIN, EC_PU);
    // seven_segment_init();
    sevensegment_display_init();
}
```

The basic setting of GPIO pins was performed through the setup function, the initialization was performed through the step_segment_decode() function, and the DP also fixed the output to zero. Loop() switches to the next state when the button is pressed and after the delay time passes, and outputs the output of the corresponding state. Then, prepare to receive the next button input by initializing the next delay and input.

![image](https://github.com/AnGyeonheal/Embedded_Control_GH/assets/118132313/61ff9dcb-272e-4173-ae6a-7dcbfaf2b8e6)

This is FSM state graph of 7-segment with out Decoder.

**GPIO.c**

```c
State_P1 FSM[10] = {
        {{S1, S0}, {0,0,0,0,0,0,1}},    // 0
        {{S2, S1}, {1,0,0,1,1,1,1}},    // 1
        {{S3, S2}, {0,0,1,0,0,1,0}},    // 2
        {{S4, S3}, {0,0,0,0,1,1,0}},    // 3
        {{S5, S4}, {1,0,0,1,1,0,0}},    // 4
        {{S6, S5}, {0,1,0,0,1,0,0}},    // 5
        {{S7, S6}, {1,1,0,0,0,0,0}},    // 6
        {{S8, S7}, {0,0,0,1,1,1,1}},    // 7
        {{S9, S8}, {0,0,0,0,0,0,0}},    // 8
        {{S0, S9}, {0,0,0,1,1,0,0}}     // 9

};
```

The above FSM graph was implemented as a structure. And this was called from the header file below.

```c
// GPIO.h
typedef struct{
    unsigned int next[2];
    unsigned int out[7];
} State_P1;

extern State_P1 FSM[10];  // {{next_state}, {a,b,c,d,e,f,g}}  FSM[state].next[Button_input] 
```

```c
void seven_segment_init(void){
    RCC_HSI_init();
    GPIO_init(GPIOA, pin_a, OUTPUT);
    GPIO_init(GPIOA, pin_b, OUTPUT);
    GPIO_init(GPIOA, pin_c, OUTPUT);
    GPIO_init(GPIOB, pin_d, OUTPUT);
    GPIO_init(GPIOC, pin_e, OUTPUT);
    GPIO_init(GPIOA, pin_f, OUTPUT);
    GPIO_init(GPIOA, pin_g, OUTPUT);
    GPIO_init(GPIOB, pin_dp, OUTPUT);

    GPIO_otype(GPIOA, pin_a, EC_PUSH_PULL);
    GPIO_otype(GPIOA, pin_b, EC_PUSH_PULL);
    GPIO_otype(GPIOA, pin_c, EC_PUSH_PULL);
    GPIO_otype(GPIOB, pin_d, EC_PUSH_PULL);
    GPIO_otype(GPIOC, pin_e, EC_PUSH_PULL);
    GPIO_otype(GPIOA, pin_f, EC_PUSH_PULL);
    GPIO_otype(GPIOA, pin_g, EC_PUSH_PULL);
    GPIO_otype(GPIOB, pin_dp, EC_PUSH_PULL);

    GPIO_pupd(GPIOA, pin_a, EC_NONE);
    GPIO_pupd(GPIOA, pin_b, EC_NONE);
    GPIO_pupd(GPIOA, pin_c, EC_NONE);
    GPIO_pupd(GPIOB, pin_d, EC_NONE);
    GPIO_pupd(GPIOC, pin_e, EC_NONE);
    GPIO_pupd(GPIOA, pin_f, EC_NONE);
    GPIO_pupd(GPIOA, pin_g, EC_NONE);
    GPIO_pupd(GPIOB, pin_dp, EC_NONE);

    GPIO_ospeed(GPIOA, pin_a, EC_MEDIUM);
    GPIO_ospeed(GPIOA, pin_b, EC_MEDIUM);
    GPIO_ospeed(GPIOA, pin_c, EC_MEDIUM);
    GPIO_ospeed(GPIOB, pin_d, EC_MEDIUM);
    GPIO_ospeed(GPIOC, pin_e, EC_MEDIUM);
    GPIO_ospeed(GPIOA, pin_f, EC_MEDIUM);
    GPIO_ospeed(GPIOA, pin_g, EC_MEDIUM);
    GPIO_ospeed(GPIOB, pin_dp, EC_MEDIUM);
}
```

```c
void seven_segment_decode(uint8_t state){
    unsigned int a, b, c, d, e, f, g;

    a = FSM[state].out[0];
    b = FSM[state].out[1];
    c = FSM[state].out[2];
    d = FSM[state].out[3];
    e = FSM[state].out[4];
    f = FSM[state].out[5];
    g = FSM[state].out[6];

    GPIO_write(GPIOA, pin_a, a);     // a
    GPIO_write(GPIOA, pin_b, b);     // b
    GPIO_write(GPIOA, pin_c, c);     // c
    GPIO_write(GPIOB, pin_d, d);     // d
    GPIO_write(GPIOC, pin_e, e);     // e
    GPIO_write(GPIOA, pin_f, f);     // f
    GPIO_write(GPIOA, pin_g, g);     // g
}
```

The function "sevent_segment_decode()" takes the output corresponding to the input state from the FSM structure and outputs it to the LED.

### iv. Results

Circuit of 7-segment without Decode 

> <img src="https://github.com/AnGyeonheal/Embedded_Control_GH/assets/118132313/de24160e-2650-4ae3-82f8-3d30f499aa5f" alt="image" style="zoom:50%;" />

[[Demo Video](https://www.youtube.com/watch?v=A_POSQJDsKc&ab_channel=%ED%95%9C%EB%8F%99%EB%8C%80%ED%95%99%EA%B5%90%EC%95%88%EA%B2%AC%ED%9E%90)](https://www.youtube.com/watch?v=A_POSQJDsKc&ab_channel=%ED%95%9C%EB%8F%99%EB%8C%80%ED%95%99%EA%B5%90%EC%95%88%EA%B2%AC%ED%9E%90)

## III. Problem 3: Using both 7-Segment Decoder and 7-segment display

### i. Procedure

Now, use the decoder chip (**74LS47**). Connect it to the bread board.

Then, you need only 4 Digital out pins of MCU to display from 0 to 9.

![img](https://424033796-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F-MgmrEstOHxu62gXxq1t%2Fuploads%2FOLBpZY2YOH4KNgHnb7du%2Fimage.png?alt=media&token=97cf1fb5-c747-40e4-b43a-4f743400bfa5)

![image](https://github.com/AnGyeonheal/Embedded_Control_GH/assets/118132313/c9dd30f7-e84e-45b6-9819-f71868ca8fb6)

### ii. Connection Diagram

![image](https://github.com/AnGyeonheal/Embedded_Control_GH/assets/118132313/031ea146-bc20-4f7e-b450-5329f288d243)

### iii. Configuration

| Digital In for Button (B1) | Digital Out for 7-Segment                     |
| :------------------------- | :-------------------------------------------- |
| Digital In                 | Digital Out                                   |
| PC13                       | PA7, PB6, PC7, PA9                            |
| PULL-UP                    | Push-Pull, No Pull-up-Pull-down, Medium Speed |

### iv. Code

```c
State_P2 FSM_D[10] = {
        {{S1, S0}, {0,0,0,0}},    // 0
        {{S2, S1}, {0,0,0,1,}},    // 1
        {{S3, S2}, {0,0,1,0,}},    // 2
        {{S4, S3}, {0,0,1,1,}},    // 3
        {{S5, S4}, {0,1,0,0,}},    // 4
        {{S6, S5}, {0,1,0,1,}},    // 5
        {{S7, S6}, {0,1,1,0,}},    // 6
        {{S8, S7}, {0,1,1,1,}},    // 7
        {{S9, S8}, {1,0,0,0,}},    // 8
        {{S0, S9}, {1,0,0,1,}}     // 9

};
```

The above FSM graph was implemented as a structure. And this was called from the header file below.

```c
// GPIO.h
typedef struct{
    unsigned int next[2];
    unsigned int out[4];
} State_P2;

extern State_P2 FSM_D[10];	
// {{next_state}, {D,C,B,A}}  FSM[state].next[Button_input]
```

```c
void sevensegment_display_init(void){
    RCC_HSI_init();

    GPIO_init(GPIOA, pin_D, OUTPUT);
    GPIO_init(GPIOB, pin_C, OUTPUT);
    GPIO_init(GPIOC, pin_B, OUTPUT);
    GPIO_init(GPIOA, pin_A, OUTPUT);

    GPIO_otype(GPIOA, pin_D, EC_PUSH_PULL);
    GPIO_otype(GPIOB, pin_C, EC_PUSH_PULL);
    GPIO_otype(GPIOC, pin_B, EC_PUSH_PULL);
    GPIO_otype(GPIOA, pin_A, EC_PUSH_PULL);

    GPIO_pupd(GPIOA, pin_D, EC_NONE);
    GPIO_pupd(GPIOB, pin_C, EC_NONE);
    GPIO_pupd(GPIOC, pin_B, EC_NONE);
    GPIO_pupd(GPIOA, pin_A, EC_NONE);

    GPIO_ospeed(GPIOA, pin_D, EC_MEDIUM);
    GPIO_ospeed(GPIOB, pin_C, EC_MEDIUM);
    GPIO_ospeed(GPIOC, pin_B, EC_MEDIUM);
    GPIO_ospeed(GPIOA, pin_A, EC_MEDIUM);
}
```

It initialize the GPIO pins

```c
void sevensegment_display(uint8_t  state){
    unsigned int D, C, B, A;

    D = FSM_D[state].out[0];
    C = FSM_D[state].out[1];
    B = FSM_D[state].out[2];
    A = FSM_D[state].out[3];

    GPIO_write(GPIOA, pin_c, D);
    GPIO_write(GPIOB, pin_d, C);
    GPIO_write(GPIOC, pin_e, B);
    GPIO_write(GPIOA, pin_f, A);

}
```

The function "sevensegment_display()" takes the output corresponding to the input state from the FSM_D structure and outputs it to the LED.

## IV. Reference

https://ykkim.gitbook.io/ec/ec-course/lab/lab-gpio-digital-inout-7segment