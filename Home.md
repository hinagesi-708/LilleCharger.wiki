Welcome to the LilleCharger wiki!
巻き上げ機停止プルグラムである

i2cでAモードの値(***)がMasterから送られたら，Aモードのスイッチ(Switch_1:RA5)が押されるまでモーター(RA4)を回す．
Bモードの値(***)だとBモードのスイッチ(Switch_2:RA0)
一回ストップがかかると(スイッチが押されると)i2cでモードの値が送られるまで止まり続ける．
                  __________
            Vdd---|1  ●   8|---Vss
  (RA5)Switch_1---|2      7|---Switch_2(RA0)
    (RA4)Mortor---|3      6|---SCL(RA1)
          (RA3)---|4      5|---SDA(RA2)
                  ==========
