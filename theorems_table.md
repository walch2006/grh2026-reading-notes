# Theorem Unit Reference Table（113 单元公开对照表）

> 四列户口本制：单元号｜Lean 锚（file:line、声明名）｜核对读数一句（中文译文，取自中译卡；cited 外部单元＝null 缺列显影）｜缺口挂 U 号（问句素材池在册）——只读导出、零新断言（derived=0）。树行与声明名取自 unit_tree（sha16=20ee2e90618b7127）；file:line 与中文一句取自中译卡（card_riemann_p2* 全集 120 卡）；缺口取自问句素材池（sha16=640723f79c08f8d8，entries=60）。

| # | 单元号 | Lean 锚 file:line | 声明名 | 核对读数一句 | 缺口挂 U 号 |
| --- | --- | --- | --- | --- | --- |
| 0 | U0 | grh-lean/grh-compact/src/Main.lean L2、L4 | `riemannHypothesis` | 黎曼猜想根声明 | — |
| 1 | U0.1 | grh-lean/grh-compact/src/New/Endgame/OneSidedCriterion.lean L4-19 | `entireL_ne_zero_of_primeError_le` | 单侧判据 | — |
| -- | U0.2.1 | null | `exists_three_term_free` | null（cited 外部单元） | — |
| 2 | U0.3 | grh-lean/grh-compact/src/New/Endgame/ShortAndEnough.lean L5-15、L134-137 | `Data.short_forms` | 短形式·定理 A | — |
| 2.1 | U0.3.1 | grh-lean/grh-compact/src/New/Seesaw/SeesawTheorem.lean L3-21 | `Data.seesaw` | 跷跷板恒等式与链顶 | — |
| 2.1.1 | U0.3.1.3 | grh-lean/grh-compact/src/New/Seesaw/SeesawTheorem.lean L3-21、L77-80 | `Data.exists_isAdmissibleComb_unfolding` | 迭代展开恒等式 | — |
| 2.1.1.1 | U0.3.1.3.1 | grh-lean/grh-compact/src/New/Seesaw/SeesawTheorem.lean L3-21、L32-38 | `Data.exists_stage_cut` | 有限割与受控覆盖重数 | — |
| 2.1.1.1.1 | U0.3.1.3.1.1 | grh-lean/grh-compact/src/New/Seesaw/UnfoldingStages.lean L7-9、L69-71 | `Data.hasNearLines_of_unfoldStage_ne_zero` | 展开函数的支撑 | — |
| 2.1.2 | U0.3.1.4 | grh-lean/grh-compact/src/New/Seesaw/DoubleLiftValue.lean L4-9、L55-57 | `ArrowPair.integral_constTermAtT_mul` | 单箭头对的跷跷板 | — |
| 2.2 | U0.3.2 | grh-lean/grh-compact/src/New/Columns/LocalStatement.lean L4-32 | `Data.weylNormSq_Bmu_le` | 复合提升的大小 | — |
| 2.2.1 | U0.3.2.1.1 | grh-lean/grh-compact/src/New/Curve/ConjugatesOfJets.lean L5-13、L157-163 | `Parameters.exists_semilinear_isJetConjugate` | theta jets 的 Galois 共轭 | — |
| 2.2.1.1 | U0.3.2.1.1.1 | grh-lean/grh-compact/src/New/Curve/ConjugateGenerator.lean L4-7、L22-25 | `Parameters.exists_isJetConjugate_generator` | 平移 theta 生成元的共轭 | — |
| 2.2.1.1.1 | U0.3.2.1.1.1.1 | grh-lean/grh-compact/src/New/Curve/FrameSections.lean L3-15、L83-88 | `Parameters.exists_finitePart_of_isTightFrame` | 紧框架给出整 theta 数据 | — |
| 2.3 | U0.3.3 | grh-lean/grh-compact/src/New/Columns/LocalStatement.lean L4-32 | `Data.exists_indexDvd_Bmu_divisible` | 单素数处整除性 | — |
| 2.3.1 | U0.3.3.1.1 | grh-lean/grh-compact/src/New/Columns/TwistedHeckeType.lean L4-24、L78-81 | `Data.chain}\texttt{$_2$}\nolinkurl{_pairTranslates_eq_smul_chain` | 层素数处的 Fourier 恒等式 | — |
| 2.3.2 | U0.3.3.2.1 | grh-lean/grh-compact/src/New/Columns/LocalStatement.lean L4-32、L103-105 | `Data.IsGoodDatum.mem_raises` | 标记集处提升数据的 Hecke 平移 | — |
| 2.3.2.1 | U0.3.3.2.1.1 | grh-lean/grh-compact/src/New/Curve/JetDivisibility.lean L4-16、L58-64 | `norm_schurJet_le` | 非分裂素数处 Schur jets 的整除性 | — |
| 2.3.3 | U0.3.3.2.2 | grh-lean/grh-compact/src/New/Columns/LocalStatement.lean L4-32、L47-49 | `Data.IsGoodDatum.exists_hecke_transfer` | 标记素数处穿过链的 Hecke 传递 | — |
| 2.3.4 | U0.3.3.3 | grh-lean/grh-compact/src/New/Columns/MarkedPrimeType.lean L3-6、L12-14 | `Data.IsMarked.hasType_markOperator` | 标记素数处缩放 Hecke 算子的初等因子 | — |
| 2.3.4.1 | U0.3.3.3.1 | grh-lean/grh-compact/src/New/TwistedHecke/ElementaryDivisors.lean L4-17、L210-216 | `TwistingData.hasType_twisted_hecke` | Frobenius 扭转 Hecke 算子的初等因子 | — |
| 2.3.4.1.1 | U0.3.3.3.1.1 | grh-lean/grh-compact/src/New/TwistedHecke/ElementaryDivisors.lean L4-17、L73-76 | `TwistingData.exists_depth_factorization` | 平移矩阵的深度因子分解 | — |
| 2.3.4.1.2 | U0.3.3.3.1.2 | grh-lean/grh-compact/src/New/TwistedHecke/ElementaryDivisors.lean L4-17、L148-152 | `TwistingData.exists_projector` | 模 w^c 的近似投影 | — |
| 2.3.4.1.2.1 | U0.3.3.3.1.2.1 | grh-lean/grh-compact/src/New/TwistedHecke/ClassMeans.lean L3-9、L73-79 | `ClassMean.exists_mean` | Levi 不变的类平均 | — |
| 2.3.4.1.2.2 | U0.3.3.3.1.2.2 | grh-lean/grh-compact/src/New/TwistedHecke/FrobeniusFactors.lean L3-7、L98-101 | `TwistingData.pow_dvd_coeff_conj_frobOperator` | Levi 共轭一般 Frobenius 算子行 β 中的整除性 | — |
| 2.3.4.1.3 | U0.3.3.3.1.3 | grh-lean/grh-compact/src/New/TwistedHecke/Counting.lean L5-16、L168-172 | `TwistingData.index_mul_finrank_excessCond_le` | 模 p 无超额形式的维数 | — |
| 2.3.4.1.3.1 | U0.3.3.3.1.3.1 | grh-lean/grh-compact/src/New/TwistedHecke/Counting.lean L5-16、L46-48 | `TwistingData.finrank_excessCond_le_volume` | 经由锥体积的维数界 | — |
| 2.3.4.1.3.1.1 | U0.3.3.3.1.3.1.1 | grh-lean/grh-compact/src/New/TwistedHecke/RootLemma.lean L3-15、L83-87 | `TwistingData.root_lemma` | 根引理 | — |
| 2.3.4.1.3.2 | U0.3.3.3.1.3.2.1 | grh-lean/grh-compact/src/New/TwistedHecke/InterlacingCone.lean L3-6、L44-46 | `volume_inter_slab_eq_signed_sum` | Frobenius 步映射下交错锥的像 | — |
| 2.3.4.1.4 | U0.3.3.3.1.4 | grh-lean/grh-compact/src/New/TwistedHecke/Counting.lean L5-16、L205-209 | `TwistingData.sum_finrank_deepForms_le` | 模 p 深形式的维数 | — |
| 3 | U0.4 | grh-lean/grh-compact/src/New/Endgame/ShortAndEnough.lean L5-15 | `Data.enough_forms` | 足够多的形式 | — |
| 3.1 | U0.4.1 | grh-lean/grh-compact/src/New/Filling/Moments.lean L6-28、L298-300 | `Filling.Fits.exists_translate_finrank_comap_le` | 抽象填充定理·二阶矩 | — |
| 3.1.1 | U0.4.1.1 | grh-lean/grh-compact/src/New/Filling/Moments.lean L11-33、L220-224 | `Filling.sum_le_of_positive_type` | 泊松级数的二阶矩：向量不动点自举 | — |
| 3.1.1.1 | U0.4.1.1.1 | grh-lean/grh-compact/src/New/Filling/Moments.lean L11-33、L102-104 | `Filling.energy_fixingSet_le` | 不动点集上的主项估计 | — |
| 3.1.1.1.1 | U0.4.1.1.1.3 | grh-lean/grh-compact/src/New/Filling/FiniteSystem.lean L4-7、L150-155 | `Filling.IsFillingLevel.sum_blocks_le_topKernel` | 顶核给出的块界 | — |
| 3.1.1.1.2 | U0.4.1.1.1.4 | grh-lean/grh-compact/src/New/Filling/CrudeEnergy.lean L3-15、L63-66 | `Filling.CharsAgree.exists_hasLevel` | 一致退化项的层次存在 | — |
| 3.1.1.1.2.1 | U0.4.1.1.1.4.1 | grh-lean/grh-compact/src/New/Filling/CrudeEnergy.lean L3-15、L43-45 | `Filling.hasCommonFlagVector_of_le` | 共享旗向量沿一致项的传播 | — |
| 3.1.1.1.3 | U0.4.1.1.1.5 | grh-lean/grh-compact/src/New/Filling/CrudeEnergy.lean L3-15、L101-107 | `Filling.energy_le_of_level_pairs` | 一致对界 | — |
| 3.1.1.1.3.1 | U0.4.1.1.1.5.1 | grh-lean/grh-compact/src/New/Filling/BlockBound.lean L4-9、L365-367 | `Filling.enorm_amplitudeSum_le_classSize` | 单层次振幅和的类大小界 | — |
| 3.1.1.1.3.1.1 | U0.4.1.1.1.5.1.1 | grh-lean/grh-compact/src/New/Filling/BlockBound.lean L4-9、L301-303 | `Filling.enorm_amplitudeSum_le_classSize_top` | 振幅和的开胞界 | — |
| 3.1.1.1.3.1.1.1 | U0.4.1.1.1.5.1.1.1 | grh-lean/grh-compact/src/New/RealPlace/OpenCellBound.lean L4-7、L13-15 | `BesselSystem.open_cell` | 一个实位处的开胞估计 | — |
| 3.1.1.1.3.1.2 | U0.4.1.1.1.5.1.3 | grh-lean/grh-compact/src/New/Filling/ThinClasses.lean L3-5、L43-47 | `Filling.tsum_schurIntegral_le` | Schur 积分的轨道界 | — |
| 3.1.1.1.3.1.2.1 | U0.4.1.1.1.5.1.3.1 | grh-lean/grh-compact/src/New/RealPlace/VolumeKernel.lean L3-6、L160-163 | `exists_kernel_frameVolume_le` | 框架体积核 | — |
| 3.1.1.1.3.2 | U0.4.1.1.1.5.2 | grh-lean/grh-compact/src/New/Filling/BlockBound.lean L4-9、L230-231 | `Filling.sum_pairWeight_le` | 单层次总对权 | — |
| 3.1.1.1.3.2.1 | U0.4.1.1.1.5.2.1 | grh-lean/grh-compact/src/New/Filling/BlockBound.lean L4-9、L127-129 | `Filling.tsum_invPowWeight_le_of_codim_le` | 带标号项的格点计数 | — |
| 3.1.1.1.3.2.2 | U0.4.1.1.1.5.2.2 | grh-lean/grh-compact/src/New/Filling/BlockBound.lean L4-9、L18-20 | `Filling.sum_latticeDisc_inv_le` | 类格的子格判别式平均 | — |
| 3.1.1.1.3.3 | U0.4.1.1.1.5.3 | grh-lean/grh-compact/src/New/Filling/LinkPairing.lean L3-6、L52-54 | `Filling.exists_lifts_linkDiscSq_le` | 提升引理 | — |
| 3.1.1.1.3.4 | U0.4.1.1.1.5.4 | grh-lean/grh-compact/src/New/Filling/LinkPairing.lean L3-6、L234-238 | `Filling.exists_link_split_le_classGauge` | 链环配对估计·承前 | — |
| -- | U0.4.2.1 | null | `Data.finrank_rows_eq_finrank_goodForms` | null（cited 外部单元） | — |
| 4 | U0.5 | grh-lean/grh-compact/src/New/Endgame/LongForms.lean L6-9、L60-62 | `Data.integral_forms_long` | 整形式很长·定理 C | — |
| 4.1 | U0.5.1 | grh-lean/grh-compact/src/New/Selmer/FitTwistsExist.lean L6-16、L20-23 | `exists_isFitFamily` | 同余很少的扭转 | — |
| 4.1.1 | U0.5.1.1.1 | grh-lean/grh-compact/src/New/Selmer/LabelledColumns.lean L5-9、L64-66 | `IsLabelledColumn.isRow` | 带标号列是行 | — |
| 4.1.2 | U0.5.1.2 | grh-lean/grh-compact/src/New/Selmer/TwistForRows.lean L3、L8-13 | `exists_mFoldTwist_selmerLengthLe` | 扭转定理 | — |
| -- | U0.5.1.2.2 | null | `Data.Pair.exists_isIntegralMeasure` | null（cited 外部单元） | — |
| 4.1.2.1 | U0.5.1.2.3 | grh-lean/grh-compact/src/New/Selmer/TwistTheorem.lean L5-16、L98-102 | `exists_anticyclotomic_twist` | 反循环扭定理 | 锚 U0.5.1.3（问句在池） |
| 4.1.2.1.1 | U0.5.1.2.3.1 | grh-lean/grh-compact/src/New/Selmer/TwistTheorem.lean L5-16、L29-33 | `exists_isPencil` | 绑扎辅助素数缩小 Selmer 模 | 锚 U0.5.3.1.7.1（问句在池） |
| 4.1.2.1.1.1 | U0.5.1.2.3.1.1 | grh-lean/grh-compact/src/New/Selmer/TiltingLemma.lean L3-9、L89-94 | `IsPencil.length_le_of_unseen_class` | 镜像引理 | 锚 U0.5.3.1.7.1（问句在池） |
| 4.1.2.1.1.1.1 | U0.5.1.2.3.1.1.1 | grh-lean/grh-compact/src/New/Selmer/LinePointPowers.lean L3-10、L14-18 | `card_le_torsion_of_isotropic` | 各向同性引理 | 锚 U0.5.1.2.3.4（问句在池） |
| 4.1.2.1.2 | U0.5.1.2.3.4 | grh-lean/grh-compact/src/New/Selmer/RootsOfUnityPoints.lean L3-12、L18-20 | `exists_root_of_unity_eval_large` | 多项式在点 ζ−1 的大值 | 锚 U0.5.2.1.1（问句在池） |
| 4.1.3 | U0.5.1.3 | grh-lean/grh-compact/src/New/Selmer/DenominatorBound.lean L7-16、L45-48 | `denominatorLe_rowBudget` | Ribet 方法：提升空间的 ℓ-进分母 | 锚 U0.5.3.1.7.1（问句在池） |
| 4.1.3.1 | U0.5.1.3.1 | grh-lean/grh-compact/src/New/Selmer/TrianglePrimes.lean L4-14、L18-23 | `exists_isPrimeTriangle` | 三角形中的 Taylor–Wiles 位 | 锚 U0.5.1.3.2（问句在池） |
| 4.1.3.1.1 | U0.5.1.3.1.1 | grh-lean/grh-compact/src/New/Selmer/ReciprocityLaw.lean L4-8、L45-47 | `exists_isLaw` | 互反律的存在 | 锚 U0.5.1.3.2.1（问句在池） |
| 4.1.3.2 | U0.5.1.3.2 | grh-lean/grh-compact/src/New/Selmer/RibetElement.lean L7-28、L116-121 | `ribet_columns` | 扭行的 Ribet 元素 | 锚 U0.5.1.3.2.1（问句在池） |
| 4.1.3.2.1 | U0.5.1.3.2.1 | grh-lean/grh-compact/src/New/Selmer/RibetFirstOrder.lean L5-10、L85-90 | `ribet_first_order` | 一阶 Ribet 引理 | 锚 U0.5.1.3.2.1.1（问句在池） |
| 4.1.3.2.1.1 | U0.5.1.3.2.1.1 | grh-lean/grh-compact/src/New/Selmer/RibetCramer.lean L3-6、L37-39 | `exists_ribet_element_cramer` | Ribet 的 Cramer 法则构造 | 锚 U0.5.1.3.2.2.2（问句在池） |
| 4.1.3.2.1.2 | U0.5.1.3.2.1.2 | grh-lean/grh-compact/src/New/Selmer/RibetFirstOrder.lean L5-10、L26-29 | `exists_mem_fittingIdeal_block` | 三角排列的绑定辅助素数把 F·∏X_j 放入 Fitting 理想 | 锚 U0.5.1.3.2.1.1（问句在池） |
| 4.1.3.2.2 | U0.5.1.3.2.2.1 | grh-lean/grh-compact/src/New/Selmer/RowBalanced.lean L6-13、L70-72 | `relLength_obeyingCocycles_le` | 遵守族的余循环的局部晶体界 | 锚 U0.5.1.3.2.2.2（问句在池） |
| 4.1.3.2.3 | U0.5.1.3.2.2.2 | grh-lean/grh-compact/src/New/Selmer/OnePlaceDefect.lean L3-5、L9-14 | `block_defect_le_at_place` | ℓ 上方单一位处的局部损失 | 锚 U0.5.1.3.2.2.2.1（问句在池） |
| 4.1.3.2.3.1 | U0.5.1.3.2.2.2.1 | grh-lean/grh-compact/src/New/Lift/ExponentTheorems.lean L5-27、L101-106 | `Lift.tame_types_exponent` | 驯型 | 锚 U0.5.1.3.2.2.2.2（问句在池） |
| 4.1.3.2.3.2 | U0.5.1.3.2.2.2.2 | grh-lean/grh-compact/src/New/Selmer/CrystallineBound.lean L4-7、L11-16 | `crystalline_defect_le` | 晶体缺陷界 | 锚 U0.5.3.2.2.3.1（问句在池） |
| 4.1.3.2.3.2.1 | U0.5.1.3.2.2.2.2.1 | grh-lean/grh-compact/src/New/Lift/LongGap.lean L3-19、L269-273 | `Lift.KummerChart.PairingSide.SidePairing.scaledCupBounds_of_points_at_cuts` | 沿割的行走 | 锚 U0.5.2.1.1.1.1.1.1（问句在池） |
| 4.1.3.2.3.2.1.1 | U0.5.1.3.2.2.2.2.1.1 | grh-lean/grh-compact/src/New/Lift/CupProductBound.lean L3-6、L80-82 | `Lift.Pairing.ScaledCupBounds.of_isSafe` | 安全准则 | 锚 U0.5.2.1.1.1.1.1.2（问句在池） |
| 4.1.3.2.3.2.1.2 | U0.5.1.3.2.2.2.2.1.2 | grh-lean/grh-compact/src/New/Lift/LongGap.lean L3-19、L239-243 | `Lift.KummerChart.PairingSide.SidePairing.isSafe_of_exponents` | 安全移动 | 锚 U0.5.2.1.1.1.1.2（问句在池） |
| 4.1.3.2.3.2.2 | U0.5.1.3.2.2.2.2.2 | grh-lean/grh-compact/src/New/Lift/SparseThickLetters.lean L3-16 | `Lift.KummerChart.PairingSide.SidePairing.scaledCupBounds_of_cut_windows` | 割给出的指数界 | 锚 U0.5.2.1.1.1.2（问句在池） |
| 4.1.3.2.3.2.2.1 | U0.5.1.3.2.2.2.2.2.1 | grh-lean/grh-compact/src/New/Lift/LongGap.lean L3-19、L461-463 | `Lift.KummerChart.PairingSide.pointsOver_nonempty_of_long_gap` | 长间隙引理 | 锚 U0.5.1.3.2.2.2.2.2（问句在池） |
| 4.1.3.2.3.2.3 | U0.5.1.3.2.2.2.2.3 | grh-lean/grh-compact/src/New/Lift/ExponentTheorems.lean L5-27、L64-69 | `Lift.KummerChart.few_low_jumps` | 少量低跳跃的晶体类 | 锚 U0.5.1.3.3.1（问句在池） |
| 4.1.3.2.3.2.3.1 | U0.5.1.3.2.2.2.2.3.1 | grh-lean/grh-compact/src/New/Lift/FewLowJumps.lean L3-7、L99-102 | `Lift.KummerChart.PairingSide.exists_relLength_deepConstants_le` | 无分歧图上因深度损失的长度 | 锚 U0.5.1.3.2.2.2.2.3（问句在池） |
| 4.1.3.2.3.2.3.1.1 | U0.5.1.3.2.2.2.2.3.1.1 | grh-lean/grh-compact/src/New/Lift/FewLowJumps.lean L3-7、L31-34 | `Lift.KummerChart.PairingSide.relLength_deepConstants_le` | 在单一因子 φ^a(E) 处提高深度 | 锚 U0.5.1.3.2.2.2.2.3（问句在池） |
| 4.1.3.3 | U0.5.1.3.3 | grh-lean/grh-compact/src/New/Patching/OnePrimeTie.lean L6-27、L184-188 | `BaseLevel.exists_diagOp_mem_ellIntegralForms` | 一个辅助层次处的变形迹 | 锚 U0.5.1.3.2.2.2.2.3（问句在池） |
| 4.1.3.3.1 | U0.5.1.3.3.1 | grh-lean/grh-compact/src/New/Patching/OnePrimeTie.lean L6-27、L91-96 | `BaseLevel.exists_tie` | Taylor–Wiles 位处的单素数绑扎 | 锚 U0.5.1.3.2.2.2.2.3（问句在池） |
| 4.2 | U0.5.2 | grh-lean/grh-compact/src/New/Rows/RowVolume.lean L3-5、L32-36 | `Data.volume_iota_eq_prod_liftVolume` | 提升链的行列式 | — |
| 4.2.1 | U0.5.2.1 | grh-lean/grh-compact/src/New/Exchange/TriangleArrows.lean L4-14、L110-112 | `Data.exists_isTriangle` | 提升与下降的三角形 | 锚 U0.5.3.1（问句在池） |
| 4.2.1.1 | U0.5.2.1.1 | grh-lean/grh-compact/src/New/Exchange/OneSquare.lean L4-11、L49-58 | `one_square` | 一个方格 | 锚 U0.5.2.1.1.1.1（问句在池） |
| 4.2.1.1.1 | U0.5.2.1.1.1.1 | grh-lean/grh-compact/src/New/Exchange/EqualRankValue.lean L5-12、L93-96 | `exchange_of_partners` | 带隐常数的伙伴数据交换 | 锚 U0.5.2.1.1.1.1.1（问句在池） |
| 4.2.1.1.1.1 | U0.5.2.1.1.1.1.1 | grh-lean/grh-compact/src/New/Exchange/RealPair.lean L4-7、L54-57 | `exists_stdExchange_top` | 塔顶：交换恒等式 | 锚 U0.5.2.1.1.1.2（问句在池） |
| 4.2.1.1.1.1.1 | U0.5.2.1.1.1.1.1.1 | grh-lean/grh-compact/src/New/Exchange/LowRankIdentity.lean L5-10、L108-110 | `stdExchange_of_periods` | 交换准则 | 锚 U0.5.1.3.2.2.2.2.2（问句在池） |
| 4.2.1.1.1.1.1.1 | U0.5.2.1.1.1.1.1.1.1 | grh-lean/grh-compact/src/New/Exchange/StandardCoefficients.lean L4-7、L14-17 | `IsEquivariantLift.apply_stdColDatum_eq_zero` | 等变提升在标准列数据上的消失 | 锚 U0.5.1.3.2.2.2.1（问句在池） |
| 4.2.1.1.1.1.1.2 | U0.5.2.1.1.1.1.1.1.3 | grh-lean/grh-compact/src/New/Exchange/NonnegativeVanishing.lean L3-6、L15-18 | `centreCoeff_eq_zero_of_not_negative` | 非负指标处的 Fourier 系数消失 | 锚 U0.5.1.3.2.2.2.1（问句在池） |
| 4.2.1.1.1.1.2 | U0.5.2.1.1.1.1.1.2 | grh-lean/grh-compact/src/New/Exchange/LowRankIdentity.lean L5-10、L72-74 | `thetaLarge_eq_apply_one_of_even_rank` | theta 积分的等秩常数性 | 锚 U0.5.2.1.1.1.1.2（问句在池） |
| 4.2.1.1.1.2 | U0.5.2.1.1.1.1.2 | grh-lean/grh-compact/src/New/Exchange/EqualRankValue.lean L5-12、L41-43 | `exists_stdExchange_removing_planes` | 从标准交换中除去双曲平面 | 锚 U0.5.2.1.1.1.1.1.1（问句在池） |
| 4.2.1.1.2 | U0.5.2.1.1.1.2 | grh-lean/grh-compact/src/New/Exchange/EqualRankValue.lean L5-12、L157-160 | `exists_equalRankThetaRatio_value` | 等秩比与特征无关 | 锚 U0.5.1.3.2.2.2.2.3（问句在池） |
| 4.2.2 | U0.5.2.2 | grh-lean/grh-compact/src/New/GaloisRep/LabelUniqueness.lean L4-8、L18-22 | `Data.occurringLabels_subsingleton` | Hecke 本征部中本原标号的唯一性 | 锚 U0.5.3.2.2.3.1（问句在池） |
| 4.2.3 | U0.5.2.3 | grh-lean/grh-compact/src/New/Trace/GoodFormTransfer.lean L3-10、L48-53 | `Data.trace_heckeOnGood_eq` | 好形式的迹转移 | 锚 U0.5.3.2.2.3.1（问句在池） |
| 4.3 | U0.5.3 | grh-lean/grh-compact/src/New/Rows/LiftVolumeHeight.lean L4-13、L97-102 | `Data.heightLe_liftVolume_ratio` | 单个提升的代价 | — |
| 4.3.1 | U0.5.3.1 | grh-lean/grh-compact/src/New/Rows/ComparisonForms.lean L5、L194-199 | `exists_comparison_forms` | 比较形式的存在 | 锚 U0.5.4.1.1（问句在池） |
| 4.3.1.1 | U0.5.3.1.1 | grh-lean/grh-compact/src/New/Rows/Separation.lean L7-23、L101-106 | `Data.cosetKernelSum_eq_fNatural` | 一个提升的扭 theta 形式位于一条直线上 | 锚 U0.5.3.1.4（问句在池） |
| 4.3.1.2 | U0.5.3.1.4 | grh-lean/grh-compact/src/New/Rows/Separation.lean L7-23、L195-198 | `Data.eq_zero_of_integral_fNatural_tableTheta` | theta 形式之积检测好形式 | 锚 U0.5.3.1.1（问句在池） |
| 4.3.1.3 | U0.5.3.1.7.1 | grh-lean/grh-compact/src/New/Rows/LineArithmetic.lean L5-14、L25-29 | `Data.lineMultiplier_integral_and_small` | 线乘子的整性与大小 | 锚 U0.5.3.2.2.3.1（问句在池） |
| 4.3.2 | U0.5.3.2 | grh-lean/grh-compact/src/New/Rows/HeckeValueHeight.lean L4-15、L218-222 | `Data.heightLe_inv_heckeValueProd_div` | 扭转 Hecke 值偿还方向 | 锚 U0.5.3.2.2.3.1（问句在池） |
| 4.3.2.1 | U0.5.3.2.2 | grh-lean/grh-compact/src/New/Rows/GluedFormTheta.lean L5-20、L26-34 | `Data.depth_indicator_jet` | 某喷流不比预测更可除 | 锚 U0.5.3.2.2.4（问句在池） |
| 4.3.2.1.1 | U0.5.3.2.2.1 | grh-lean/grh-compact/src/New/Curve/KatzDivisibility.lean L4-7、L11-14 | `CMLattice.katz_divisibility_limit` | 形式群中 Taylor 系数整除性的尖锐性 | 锚 U0.5.3.2.2.3.1（问句在池） |
| 4.3.2.1.2 | U0.5.3.2.2.2 | grh-lean/grh-compact/src/New/Curve/DepthPairs.lean L4-7、L31-34 | `Data.exists_isFrobPacking` | 非分裂素数处的 Frobenius 打包 | 锚 U0.5.3.2.3（问句在池） |
| 4.3.2.1.3 | U0.5.3.2.2.3 | grh-lean/grh-compact/src/New/Curve/DepthPairs.lean L4-7、L93-101 | `exists_hasLargeSplit_of_pairs` | 非分裂素数处 theta 积的配对导数 | 锚 U0.5.3.2.3（问句在池） |
| 4.3.2.1.3.1 | U0.5.3.2.2.3.1 | grh-lean/grh-compact/src/New/Curve/ThetaProducts.lean L4-7、L78-86 | `Parameters.thetaProducts_normal_form` | 非分裂素数处 theta 积的正规形 | 锚 U0.5.3.2.2.4（问句在池） |
| 4.3.2.1.3.1.1 | U0.5.3.2.2.3.1.1 | grh-lean/grh-compact/src/New/Curve/FormalParameter.lean L4-17、L124-132 | `CMLattice.exists_formal_parameter` | 非分裂素数处 theta 级数的正规形 | 锚 U0.5.3.2.2.4（问句在池） |
| 4.3.2.1.4 | U0.5.3.2.2.4 | grh-lean/grh-compact/src/New/Curve/TightFrameExists.lean L3-6、L87-90 | `Parameters.exists_isTightFrame` | 任意大长度的紧框架 | 锚 U0.5.3.2.3（问句在池） |
| 4.3.2.2 | U0.5.3.2.3 | grh-lean/grh-compact/src/New/Rows/HeckeValueHeight.lean L4-15、L82-87 | `Data.exists_test_form_inner_kernelForm` | 块测试形式 | 锚 U0.5.3.2.3.1.1.1（问句在池） |
| 4.3.2.2.1 | U0.5.3.2.3.1 | grh-lean/grh-compact/src/New/Rows/MemberOrthogonality.lean L4-15、L55-62 | `stdClassSum_period_eq_zero` | 伪提升的 theta 周期消失 | 锚 U0.5.3.2.3.1.1.1（问句在池） |
| 4.3.2.2.1.1 | U0.5.3.2.3.1.1 | grh-lean/grh-compact/src/New/Rows/MemberOrthogonality.lean L4-15、L29-35 | `descentsVanish_hypSum` | 伪提升的下降塔 | 锚 U0.5.3.2.3.1.1.1（问句在池） |
| 4.3.2.2.1.1.1 | U0.5.3.2.3.1.1.1 | grh-lean/grh-compact/src/New/SiegelWeil/AuxPairVanishing.lean L3-6、L56-59 | `AuxPair.descentsVanish_of_reflectionSum` | 由反射和与辅助数据得到下降的消失 | 锚 U0.5.3.2.3.1.1.2（问句在池） |
| 4.3.2.2.1.1.2 | U0.5.3.2.3.1.1.2 | grh-lean/grh-compact/src/New/SiegelWeil/DescentsVanishPlanes.lean L3-6、L45-49 | `descentsVanish_add_planes` | 沿双曲平面塔的下降 | 锚 U0.5.3.2.3.1.1.1（问句在池） |
| 4.4 | U0.5.4.1 | grh-lean/grh-compact/src/New/Exchange/CrudeRows.lean L4-13、L186-190 | `Data.crude_rows` | 粗行：整扭转提升与有界共轭 | — |
| 4.4.1 | U0.5.4.1.1 | grh-lean/grh-compact/src/New/Exchange/CrudeRows.lean L4-13、L19-22 | `Data.exists_isTidy_integral_eq_gridPeriod` | 扭提升配对是 0 阶网格周期 | 锚 U0.5.4.1.2（问句在池） |
| 4.4.1.1 | U0.5.4.1.1.1 | grh-lean/grh-compact/src/New/Exchange/RowsReached.lean L4-14、L137-141 | `Data.eq_zero_of_orthogonal_gridLevelForms` | 深层次限制检测 Y0 上的形式 | 锚 U0.5.4.1.2.1（问句在池） |
| 4.4.1.1.1 | U0.5.4.1.1.1.1 | grh-lean/grh-compact/src/New/Exchange/RowsReached.lean L4-14、L64-66 | `eq_zero_of_petersson_restrict_eq_zero` | 深层次限制检测大间隙形式 | 锚 U0.5.4.1.2（问句在池） |
| 4.4.2 | U0.5.4.1.2 | grh-lean/grh-compact/src/New/Exchange/CrudeRows.lean L4-13、L106-108 | `Data.gridPeriod_climb` | 网格爬升 | 锚 U0.5.4.1.2.1（问句在池） |
| 4.4.2.1 | U0.5.4.1.2.1 | grh-lean/grh-compact/src/New/Exchange/GridMove.lean L4-8、L237-241 | `Data.IsTidy.exists_square_move` | 方格移动 | 锚 U0.5.4.1.2（问句在池） |

*导出读数（2026-12-26 现算）：树行 116＝编号 113＋cited 3｜有 file:line 113、null file 3（cited 3＋编号缺 file 0：无）｜挂问句单元 60／113＝53%（池 60 问）｜三 cited 行为外部引用单元不计 113、无中译卡属预期（缺列显影）｜只读合并零新断言｜躯体机械步*
