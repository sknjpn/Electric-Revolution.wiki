# MachineAPI
MachineAPIは機械制御用APIです。

# 関数一覧

` setNodeAt(double x, double y) `
- x：配置する機械内座標X
- y：配置する機械内座標Y
- 戻り値：Nodeクラス  

Signalを扱うNodeを機械内座標(x, y)に配置します。

例：

``` Lua
node = setNodeAt(0.5, 0.25)
```
--- 

` setGasTankAt(int x, int y) `
- x：配置する機械内座標X
- y：配置する機械内座標Y
- 戻り値：GasTankクラス  

Gasを扱うGasTankを機械内座標(x, y)に配置します。

例：

``` Lua
gas = setGasTankAt(1, 0)
```
--- 
