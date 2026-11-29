# Trunk 实验笔记（2025年X月X日）

## 今天学的内容
- Trunk 链路的作用：让一条线跑多个 VLAN

## 关键配置命令
- 进入端口：interface g0/0/1
- 配 trunk：port link-type trunk
- 放行 VLAN：port trunk allow-pass vlan 10 20

## 踩的坑
- 两端都要配 trunk，只配一边不同 VLAN 就不通
