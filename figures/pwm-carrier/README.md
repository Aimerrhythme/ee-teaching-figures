# 三角载波比较生成 SPWM

## 用途
《电力电子技术》逆变器 / SPWM 一节；《电机控制》PWM 调制讲解。

## 符号
- 蓝：三角载波 u_c（幅值 Ucm，频率 f_c）
- 红：正弦调制波 u_r（频率 f_r）
- 黑：输出 PWM 电压 u_o（高电平 Ud/2，示意）
- u_r > u_c 输出高，否则输出低；调制比 m = Ucm_r / Ucm，频率比 N = f_c / f_r

## 可修改处
调制比、频率比（示意图中 N=3，便于看清）、输出电平标注。

## 教学使用提示
本图自绘，可用于教学，注明出处。

## 配套实验

从[调制波与载波工具](https://github.com/Aimerrhythme/ee-lab-toolkit/tree/main/tools/pwm-waveform)观察占空比变化，再对照[并网电流控制案例](https://github.com/Aimerrhythme/ee-sim-case-cards/tree/main/cases/grid-tie-inverter-pr)中的开关模型与平均模型。
