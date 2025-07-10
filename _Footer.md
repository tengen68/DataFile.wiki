<?xml version="1.0" encoding="utf-16"?>
<ShowPlanXML xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema" Version="1.564" Build="16.0.4120.1" xmlns="http://schemas.microsoft.com/sqlserver/2004/07/showplan">
  <BatchSequence>
    <Batch>
      <Statements>
        <StmtSimple StatementCompId="1" StatementId="1" StatementText="DECLARE @__code_0 varchar(50) = '26310201';&#xD;&#xA;" StatementType="ASSIGN" RetrievedFromCache="false" />
      </Statements>
      <Statements>
        <StmtSimple StatementCompId="2" StatementId="2" StatementText="DECLARE @__type_1 varchar(50) = 'AddressLevel4';&#xD;&#xA;&#xD;&#xA;" StatementType="ASSIGN" RetrievedFromCache="false" />
      </Statements>
      <Statements>
        <StmtSimple StatementCompId="3" StatementEstRows="1.00004" StatementId="3" StatementOptmLevel="FULL" StatementOptmEarlyAbortReason="GoodEnoughPlanFound" CardinalityEstimationModelVersion="160" StatementSubTreeCost="0.0308664" StatementText="SELECT [s].[Code], [s].[Type], [s].[CreateTime], [s].[CreateUserNo], [s].[Description], [s].[IsEnable], [s].[IsSystemGen], [s].[LanguageEnglish], [s].[LanguageLocal], [s].[Name], [s].[ParentCode], [s].[SortNo], [s].[UpdateTime], [s].[UpdateUserNo], [s0].[Code], [s0].[Type], [s0].[I18nCode], [s0].[I18nValue]&#xD;&#xA;FROM [id-ba_common].[common].[SystemDropDownList] AS [s]&#xD;&#xA;LEFT JOIN [id-ba_common].[common].[SystemDropDownListI18n] AS [s0] ON ([s].[Code] = [s0].[Code]) AND ([s].[Type] = [s0].[Type])&#xD;&#xA;WHERE (([s].[Code] = @__code_0) OR ([s].[ParentCode] = @__code_0)) AND ([s].[Type] = @__type_1)&#xD;&#xA;ORDER BY [s].[Code], [s].[Type], [s0].[Code], [s0].[Type]" StatementType="SELECT" QueryHash="0x673CA42D6C6D3088" QueryPlanHash="0xE21C1C32B3B143B6" RetrievedFromCache="false" SecurityPolicyApplied="false">
          <StatementSetOptions ANSI_NULLS="true" ANSI_PADDING="true" ANSI_WARNINGS="true" ARITHABORT="true" CONCAT_NULL_YIELDS_NULL="true" NUMERIC_ROUNDABORT="false" QUOTED_IDENTIFIER="true" />
          <QueryPlan CachedPlanSize="72" CompileTime="5" CompileCPU="5" CompileMemory="728">
            <MemoryGrantInfo SerialRequiredMemory="512" SerialDesiredMemory="544" GrantedMemory="0" MaxUsedMemory="0" />
            <OptimizerHardwareDependentProperties EstimatedAvailableMemoryGrant="655360" EstimatedPagesCached="163840" EstimatedAvailableDegreeOfParallelism="2" MaxCompileMemory="14134104" />
            <OptimizerStatsUsage>
              <StatisticsInfo Database="[id-ba_common]" Schema="[common]" Table="[SystemDropDownListI18n]" Statistics="[PK_SystemDropDownListI18nId]" ModificationCount="892" SamplingPercent="100" LastUpdate="2024-10-18T17:16:57.3" />
              <StatisticsInfo Database="[id-ba_common]" Schema="[common]" Table="[SystemDropDownList]" Statistics="[PK_SystemDropDownList]" ModificationCount="0" SamplingPercent="60.0831" LastUpdate="2025-07-04T14:32:51.93" />
              <StatisticsInfo Database="[id-ba_common]" Schema="[common]" Table="[SystemDropDownList]" Statistics="[IX_SystemDropDownList_ParentCode]" ModificationCount="0" SamplingPercent="100" LastUpdate="2025-07-10T13:32:35.28" />
              <StatisticsInfo Database="[id-ba_common]" Schema="[common]" Table="[SystemDropDownList]" Statistics="[IX_SystemDropDownList_Type]" ModificationCount="0" SamplingPercent="60.4816" LastUpdate="2025-07-04T14:32:52.06" />
              <StatisticsInfo Database="[id-ba_common]" Schema="[common]" Table="[SystemDropDownListI18n]" Statistics="[_WA_Sys_00000002_4AB81AF0]" ModificationCount="891" SamplingPercent="100" LastUpdate="2024-10-18T17:16:57.39" />
            </OptimizerStatsUsage>
            <TraceFlags IsCompileTime="true">
              <TraceFlag Value="3226" Scope="Global" />
            </TraceFlags>
            <RelOp AvgRowSize="1021" EstimateCPU="4.18E-06" EstimateIO="0" EstimateRebinds="0" EstimateRewinds="0" EstimatedExecutionMode="Row" EstimateRows="1.00004" LogicalOp="Left Outer Join" NodeId="0" Parallel="false" PhysicalOp="Nested Loops" EstimatedTotalSubtreeCost="0.0308664">
              <OutputList>
                <ColumnReference Database="[id-ba_common]" Schema="[common]" Table="[SystemDropDownList]" Alias="[s]" Column="Code" />
                <ColumnReference Database="[id-ba_common]" Schema="[common]" Table="[SystemDropDownList]" Alias="[s]" Column="Type" />
                <ColumnReference Database="[id-ba_common]" Schema="[common]" Table="[SystemDropDownList]" Alias="[s]" Column="Name" />
                <ColumnReference Database="[id-ba_common]" Schema="[common]" Table="[SystemDropDownList]" Alias="[s]" Column="LanguageEnglish" />
                <ColumnReference Database="[id-ba_common]" Schema="[common]" Table="[SystemDropDownList]" Alias="[s]" Column="LanguageLocal" />
                <ColumnReference Database="[id-ba_common]" Schema="[common]" Table="[SystemDropDownList]" Alias="[s]" Column="Description" />
                <ColumnReference Database="[id-ba_common]" Schema="[common]" Table="[SystemDropDownList]" Alias="[s]" Column="ParentCode" />
                <ColumnReference Database="[id-ba_common]" Schema="[common]" Table="[SystemDropDownList]" Alias="[s]" Column="SortNo" />
                <ColumnReference Database="[id-ba_common]" Schema="[common]" Table="[SystemDropDownList]" Alias="[s]" Column="IsEnable" />
                <ColumnReference Database="[id-ba_common]" Schema="[common]" Table="[SystemDropDownList]" Alias="[s]" Column="IsSystemGen" />
                <ColumnReference Database="[id-ba_common]" Schema="[common]" Table="[SystemDropDownList]" Alias="[s]" Column="CreateUserNo" />
                <ColumnReference Database="[id-ba_common]" Schema="[common]" Table="[SystemDropDownList]" Alias="[s]" Column="CreateTime" />
                <ColumnReference Database="[id-ba_common]" Schema="[common]" Table="[SystemDropDownList]" Alias="[s]" Column="UpdateUserNo" />
                <ColumnReference Database="[id-ba_common]" Schema="[common]" Table="[SystemDropDownList]" Alias="[s]" Column="UpdateTime" />
                <ColumnReference Database="[id-ba_common]" Schema="[common]" Table="[SystemDropDownListI18n]" Alias="[s0]" Column="Code" />
                <ColumnReference Database="[id-ba_common]" Schema="[common]" Table="[SystemDropDownListI18n]" Alias="[s0]" Column="Type" />
                <ColumnReference Database="[id-ba_common]" Schema="[common]" Table="[SystemDropDownListI18n]" Alias="[s0]" Column="I18nCode" />
                <ColumnReference Database="[id-ba_common]" Schema="[common]" Table="[SystemDropDownListI18n]" Alias="[s0]" Column="I18nValue" />
              </OutputList>
              <NestedLoops Optimized="false">
                <OuterReferences>
                  <ColumnReference Database="[id-ba_common]" Schema="[common]" Table="[SystemDropDownList]" Alias="[s]" Column="Code" />
                </OuterReferences>
                <RelOp AvgRowSize="783" EstimateCPU="0.000100783" EstimateIO="0.0112613" EstimateRebinds="0" EstimateRewinds="0" EstimatedExecutionMode="Row" EstimateRows="1" LogicalOp="Sort" NodeId="1" Parallel="false" PhysicalOp="Sort" EstimatedTotalSubtreeCost="0.0275791">
                  <OutputList>
                    <ColumnReference Database="[id-ba_common]" Schema="[common]" Table="[SystemDropDownList]" Alias="[s]" Column="Code" />
                    <ColumnReference Database="[id-ba_common]" Schema="[common]" Table="[SystemDropDownList]" Alias="[s]" Column="Type" />
                    <ColumnReference Database="[id-ba_common]" Schema="[common]" Table="[SystemDropDownList]" Alias="[s]" Column="Name" />
                    <ColumnReference Database="[id-ba_common]" Schema="[common]" Table="[SystemDropDownList]" Alias="[s]" Column="LanguageEnglish" />
                    <ColumnReference Database="[id-ba_common]" Schema="[common]" Table="[SystemDropDownList]" Alias="[s]" Column="LanguageLocal" />
                    <ColumnReference Database="[id-ba_common]" Schema="[common]" Table="[SystemDropDownList]" Alias="[s]" Column="Description" />
                    <ColumnReference Database="[id-ba_common]" Schema="[common]" Table="[SystemDropDownList]" Alias="[s]" Column="ParentCode" />
                    <ColumnReference Database="[id-ba_common]" Schema="[common]" Table="[SystemDropDownList]" Alias="[s]" Column="SortNo" />
                    <ColumnReference Database="[id-ba_common]" Schema="[common]" Table="[SystemDropDownList]" Alias="[s]" Column="IsEnable" />
                    <ColumnReference Database="[id-ba_common]" Schema="[common]" Table="[SystemDropDownList]" Alias="[s]" Column="IsSystemGen" />
                    <ColumnReference Database="[id-ba_common]" Schema="[common]" Table="[SystemDropDownList]" Alias="[s]" Column="CreateUserNo" />
                    <ColumnReference Database="[id-ba_common]" Schema="[common]" Table="[SystemDropDownList]" Alias="[s]" Column="CreateTime" />
                    <ColumnReference Database="[id-ba_common]" Schema="[common]" Table="[SystemDropDownList]" Alias="[s]" Column="UpdateUserNo" />
                    <ColumnReference Database="[id-ba_common]" Schema="[common]" Table="[SystemDropDownList]" Alias="[s]" Column="UpdateTime" />
                  </OutputList>
                  <MemoryFractions Input="1" Output="1" />
                  <Sort Distinct="false">
                    <OrderBy>
                      <OrderByColumn Ascending="true">
                        <ColumnReference Database="[id-ba_common]" Schema="[common]" Table="[SystemDropDownList]" Alias="[s]" Column="Code" />
                      </OrderByColumn>
                    </OrderBy>
                    <RelOp AvgRowSize="783" EstimateCPU="6.27E-06" EstimateIO="0" EstimateRebinds="0" EstimateRewinds="0" EstimatedExecutionMode="Row" EstimateRows="1" LogicalOp="Inner Join" NodeId="2" Parallel="false" PhysicalOp="Nested Loops" EstimatedTotalSubtreeCost="0.0162171">
                      <OutputList>
                        <ColumnReference Database="[id-ba_common]" Schema="[common]" Table="[SystemDropDownList]" Alias="[s]" Column="Code" />
                        <ColumnReference Database="[id-ba_common]" Schema="[common]" Table="[SystemDropDownList]" Alias="[s]" Column="Type" />
                        <ColumnReference Database="[id-ba_common]" Schema="[common]" Table="[SystemDropDownList]" Alias="[s]" Column="Name" />
                        <ColumnReference Database="[id-ba_common]" Schema="[common]" Table="[SystemDropDownList]" Alias="[s]" Column="LanguageEnglish" />
                        <ColumnReference Database="[id-ba_common]" Schema="[common]" Table="[SystemDropDownList]" Alias="[s]" Column="LanguageLocal" />
                        <ColumnReference Database="[id-ba_common]" Schema="[common]" Table="[SystemDropDownList]" Alias="[s]" Column="Description" />
                        <ColumnReference Database="[id-ba_common]" Schema="[common]" Table="[SystemDropDownList]" Alias="[s]" Column="ParentCode" />
                        <ColumnReference Database="[id-ba_common]" Schema="[common]" Table="[SystemDropDownList]" Alias="[s]" Column="SortNo" />
                        <ColumnReference Database="[id-ba_common]" Schema="[common]" Table="[SystemDropDownList]" Alias="[s]" Column="IsEnable" />
                        <ColumnReference Database="[id-ba_common]" Schema="[common]" Table="[SystemDropDownList]" Alias="[s]" Column="IsSystemGen" />
                        <ColumnReference Database="[id-ba_common]" Schema="[common]" Table="[SystemDropDownList]" Alias="[s]" Column="CreateUserNo" />
                        <ColumnReference Database="[id-ba_common]" Schema="[common]" Table="[SystemDropDownList]" Alias="[s]" Column="CreateTime" />
                        <ColumnReference Database="[id-ba_common]" Schema="[common]" Table="[SystemDropDownList]" Alias="[s]" Column="UpdateUserNo" />
                        <ColumnReference Database="[id-ba_common]" Schema="[common]" Table="[SystemDropDownList]" Alias="[s]" Column="UpdateTime" />
                      </OutputList>
                      <NestedLoops Optimized="false">
                        <OuterReferences>
                          <ColumnReference Database="[id-ba_common]" Schema="[common]" Table="[SystemDropDownList]" Alias="[s]" Column="Code" />
                          <ColumnReference Database="[id-ba_common]" Schema="[common]" Table="[SystemDropDownList]" Alias="[s]" Column="Type" />
                        </OuterReferences>
                        <RelOp AvgRowSize="241" EstimateCPU="1.75E-06" EstimateIO="0" EstimateRebinds="0" EstimateRewinds="0" EstimatedExecutionMode="Row" EstimateRows="1.5" LogicalOp="Aggregate" NodeId="3" Parallel="false" PhysicalOp="Stream Aggregate" EstimatedTotalSubtreeCost="0.0121885">
                          <OutputList>
                            <ColumnReference Database="[id-ba_common]" Schema="[common]" Table="[SystemDropDownList]" Alias="[s]" Column="Code" />
                            <ColumnReference Database="[id-ba_common]" Schema="[common]" Table="[SystemDropDownList]" Alias="[s]" Column="Type" />
                            <ColumnReference Database="[id-ba_common]" Schema="[common]" Table="[SystemDropDownList]" Alias="[s]" Column="Name" />
                            <ColumnReference Database="[id-ba_common]" Schema="[common]" Table="[SystemDropDownList]" Alias="[s]" Column="ParentCode" />
                          </OutputList>
                          <StreamAggregate>
                            <DefinedValues>
                              <DefinedValue>
                                <ColumnReference Database="[id-ba_common]" Schema="[common]" Table="[SystemDropDownList]" Alias="[s]" Column="Type" />
                                <ScalarOperator ScalarString="ANY([id-ba_common].[common].[SystemDropDownList].[Type] as [s].[Type])">
                                  <Aggregate AggType="ANY" Distinct="false">
                                    <ScalarOperator>
                                      <Identifier>
                                        <ColumnReference Database="[id-ba_common]" Schema="[common]" Table="[SystemDropDownList]" Alias="[s]" Column="Type" />
                                      </Identifier>
                                    </ScalarOperator>
                                  </Aggregate>
                                </ScalarOperator>
                              </DefinedValue>
                              <DefinedValue>
                                <ColumnReference Database="[id-ba_common]" Schema="[common]" Table="[SystemDropDownList]" Alias="[s]" Column="Name" />
                                <ScalarOperator ScalarString="ANY([id-ba_common].[common].[SystemDropDownList].[Name] as [s].[Name])">
                                  <Aggregate AggType="ANY" Distinct="false">
                                    <ScalarOperator>
                                      <Identifier>
                                        <ColumnReference Database="[id-ba_common]" Schema="[common]" Table="[SystemDropDownList]" Alias="[s]" Column="Name" />
                                      </Identifier>
                                    </ScalarOperator>
                                  </Aggregate>
                                </ScalarOperator>
                              </DefinedValue>
                              <DefinedValue>
                                <ColumnReference Database="[id-ba_common]" Schema="[common]" Table="[SystemDropDownList]" Alias="[s]" Column="ParentCode" />
                                <ScalarOperator ScalarString="ANY([id-ba_common].[common].[SystemDropDownList].[ParentCode] as [s].[ParentCode])">
                                  <Aggregate AggType="ANY" Distinct="false">
                                    <ScalarOperator>
                                      <Identifier>
                                        <ColumnReference Database="[id-ba_common]" Schema="[common]" Table="[SystemDropDownList]" Alias="[s]" Column="ParentCode" />
                                      </Identifier>
                                    </ScalarOperator>
                                  </Aggregate>
                                </ScalarOperator>
                              </DefinedValue>
                            </DefinedValues>
                            <GroupBy>
                              <ColumnReference Database="[id-ba_common]" Schema="[common]" Table="[SystemDropDownList]" Alias="[s]" Column="Code" />
                            </GroupBy>
                            <RelOp AvgRowSize="241" EstimateCPU="0.0056023" EstimateIO="0" EstimateRebinds="0" EstimateRewinds="0" EstimatedExecutionMode="Row" EstimateRows="2" LogicalOp="Concatenation" NodeId="4" Parallel="false" PhysicalOp="Merge Join" EstimatedTotalSubtreeCost="0.0121867">
                              <OutputList>
                                <ColumnReference Database="[id-ba_common]" Schema="[common]" Table="[SystemDropDownList]" Alias="[s]" Column="Code" />
                                <ColumnReference Database="[id-ba_common]" Schema="[common]" Table="[SystemDropDownList]" Alias="[s]" Column="Type" />
                                <ColumnReference Database="[id-ba_common]" Schema="[common]" Table="[SystemDropDownList]" Alias="[s]" Column="Name" />
                                <ColumnReference Database="[id-ba_common]" Schema="[common]" Table="[SystemDropDownList]" Alias="[s]" Column="ParentCode" />
                              </OutputList>
                              <Merge>
                                <DefinedValues>
                                  <DefinedValue>
                                    <ColumnReference Database="[id-ba_common]" Schema="[common]" Table="[SystemDropDownList]" Alias="[s]" Column="Code" />
                                    <ColumnReference Database="[id-ba_common]" Schema="[common]" Table="[SystemDropDownList]" Alias="[s]" Column="Code" />
                                    <ColumnReference Database="[id-ba_common]" Schema="[common]" Table="[SystemDropDownList]" Alias="[s]" Column="Code" />
                                  </DefinedValue>
                                  <DefinedValue>
                                    <ColumnReference Database="[id-ba_common]" Schema="[common]" Table="[SystemDropDownList]" Alias="[s]" Column="Type" />
                                    <ColumnReference Database="[id-ba_common]" Schema="[common]" Table="[SystemDropDownList]" Alias="[s]" Column="Type" />
                                    <ColumnReference Database="[id-ba_common]" Schema="[common]" Table="[SystemDropDownList]" Alias="[s]" Column="Type" />
                                  </DefinedValue>
                                  <DefinedValue>
                                    <ColumnReference Database="[id-ba_common]" Schema="[common]" Table="[SystemDropDownList]" Alias="[s]" Column="Name" />
                                    <ColumnReference Database="[id-ba_common]" Schema="[common]" Table="[SystemDropDownList]" Alias="[s]" Column="Name" />
                                    <ColumnReference Database="[id-ba_common]" Schema="[common]" Table="[SystemDropDownList]" Alias="[s]" Column="Name" />
                                  </DefinedValue>
                                  <DefinedValue>
                                    <ColumnReference Database="[id-ba_common]" Schema="[common]" Table="[SystemDropDownList]" Alias="[s]" Column="ParentCode" />
                                    <ColumnReference Database="[id-ba_common]" Schema="[common]" Table="[SystemDropDownList]" Alias="[s]" Column="ParentCode" />
                                    <ColumnReference Database="[id-ba_common]" Schema="[common]" Table="[SystemDropDownList]" Alias="[s]" Column="ParentCode" />
                                  </DefinedValue>
                                </DefinedValues>
                                <RelOp AvgRowSize="241" EstimateCPU="0.0001581" EstimateIO="0.003125" EstimateRebinds="0" EstimateRewinds="0" EstimatedExecutionMode="Row" EstimateRows="1" EstimatedRowsRead="1" LogicalOp="Clustered Index Seek" NodeId="5" Parallel="false" PhysicalOp="Clustered Index Seek" EstimatedTotalSubtreeCost="0.0032831" TableCardinality="98387">
                                  <OutputList>
                                    <ColumnReference Database="[id-ba_common]" Schema="[common]" Table="[SystemDropDownList]" Alias="[s]" Column="Code" />
                                    <ColumnReference Database="[id-ba_common]" Schema="[common]" Table="[SystemDropDownList]" Alias="[s]" Column="Type" />
                                    <ColumnReference Database="[id-ba_common]" Schema="[common]" Table="[SystemDropDownList]" Alias="[s]" Column="Name" />
                                    <ColumnReference Database="[id-ba_common]" Schema="[common]" Table="[SystemDropDownList]" Alias="[s]" Column="ParentCode" />
                                  </OutputList>
                                  <IndexScan Ordered="true" ScanDirection="FORWARD" ForcedIndex="false" ForceSeek="false" ForceScan="false" NoExpandHint="false" Storage="RowStore">
                                    <DefinedValues>
                                      <DefinedValue>
                                        <ColumnReference Database="[id-ba_common]" Schema="[common]" Table="[SystemDropDownList]" Alias="[s]" Column="Code" />
                                      </DefinedValue>
                                      <DefinedValue>
                                        <ColumnReference Database="[id-ba_common]" Schema="[common]" Table="[SystemDropDownList]" Alias="[s]" Column="Type" />
                                      </DefinedValue>
                                      <DefinedValue>
                                        <ColumnReference Database="[id-ba_common]" Schema="[common]" Table="[SystemDropDownList]" Alias="[s]" Column="Name" />
                                      </DefinedValue>
                                      <DefinedValue>
                                        <ColumnReference Database="[id-ba_common]" Schema="[common]" Table="[SystemDropDownList]" Alias="[s]" Column="ParentCode" />
                                      </DefinedValue>
                                    </DefinedValues>
                                    <Object Database="[id-ba_common]" Schema="[common]" Table="[SystemDropDownList]" Index="[PK_SystemDropDownList]" Alias="[s]" IndexKind="Clustered" Storage="RowStore" />
                                    <SeekPredicates>
                                      <SeekPredicateNew>
                                        <SeekKeys>
                                          <Prefix ScanType="EQ">
                                            <RangeColumns>
                                              <ColumnReference Database="[id-ba_common]" Schema="[common]" Table="[SystemDropDownList]" Alias="[s]" Column="Code" />
                                              <ColumnReference Database="[id-ba_common]" Schema="[common]" Table="[SystemDropDownList]" Alias="[s]" Column="Type" />
                                            </RangeColumns>
                                            <RangeExpressions>
                                              <ScalarOperator ScalarString="[@__code_0]">
                                                <Identifier>
                                                  <ColumnReference Column="@__code_0" />
                                                </Identifier>
                                              </ScalarOperator>
                                              <ScalarOperator ScalarString="[@__type_1]">
                                                <Identifier>
                                                  <ColumnReference Column="@__type_1" />
                                                </Identifier>
                                              </ScalarOperator>
                                            </RangeExpressions>
                                          </Prefix>
                                        </SeekKeys>
                                      </SeekPredicateNew>
                                    </SeekPredicates>
                                  </IndexScan>
                                </RelOp>
                                <RelOp AvgRowSize="241" EstimateCPU="0.00017046" EstimateIO="0.003125" EstimateRebinds="0" EstimateRewinds="0" EstimatedExecutionMode="Row" EstimateRows="1" EstimatedRowsRead="12.2363" LogicalOp="Index Seek" NodeId="6" Parallel="false" PhysicalOp="Index Seek" EstimatedTotalSubtreeCost="0.00329546" TableCardinality="98387">
                                  <OutputList>
                                    <ColumnReference Database="[id-ba_common]" Schema="[common]" Table="[SystemDropDownList]" Alias="[s]" Column="Code" />
                                    <ColumnReference Database="[id-ba_common]" Schema="[common]" Table="[SystemDropDownList]" Alias="[s]" Column="Type" />
                                    <ColumnReference Database="[id-ba_common]" Schema="[common]" Table="[SystemDropDownList]" Alias="[s]" Column="Name" />
                                    <ColumnReference Database="[id-ba_common]" Schema="[common]" Table="[SystemDropDownList]" Alias="[s]" Column="ParentCode" />
                                  </OutputList>
                                  <IndexScan Ordered="true" ScanDirection="FORWARD" ForcedIndex="false" ForceSeek="false" ForceScan="false" NoExpandHint="false" Storage="RowStore">
                                    <DefinedValues>
                                      <DefinedValue>
                                        <ColumnReference Database="[id-ba_common]" Schema="[common]" Table="[SystemDropDownList]" Alias="[s]" Column="Code" />
                                      </DefinedValue>
                                      <DefinedValue>
                                        <ColumnReference Database="[id-ba_common]" Schema="[common]" Table="[SystemDropDownList]" Alias="[s]" Column="Type" />
                                      </DefinedValue>
                                      <DefinedValue>
                                        <ColumnReference Database="[id-ba_common]" Schema="[common]" Table="[SystemDropDownList]" Alias="[s]" Column="Name" />
                                      </DefinedValue>
                                      <DefinedValue>
                                        <ColumnReference Database="[id-ba_common]" Schema="[common]" Table="[SystemDropDownList]" Alias="[s]" Column="ParentCode" />
                                      </DefinedValue>
                                    </DefinedValues>
                                    <Object Database="[id-ba_common]" Schema="[common]" Table="[SystemDropDownList]" Index="[IX_SystemDropDownList_ParentCode]" Alias="[s]" IndexKind="NonClustered" Storage="RowStore" />
                                    <SeekPredicates>
                                      <SeekPredicateNew>
                                        <SeekKeys>
                                          <Prefix ScanType="EQ">
                                            <RangeColumns>
                                              <ColumnReference Database="[id-ba_common]" Schema="[common]" Table="[SystemDropDownList]" Alias="[s]" Column="ParentCode" />
                                            </RangeColumns>
                                            <RangeExpressions>
                                              <ScalarOperator ScalarString="[@__code_0]">
                                                <Identifier>
                                                  <ColumnReference Column="@__code_0" />
                                                </Identifier>
                                              </ScalarOperator>
                                            </RangeExpressions>
                                          </Prefix>
                                        </SeekKeys>
                                      </SeekPredicateNew>
                                    </SeekPredicates>
                                    <Predicate>
                                      <ScalarOperator ScalarString="[id-ba_common].[common].[SystemDropDownList].[Type] as [s].[Type]=[@__type_1]">
                                        <Compare CompareOp="EQ">
                                          <ScalarOperator>
                                            <Identifier>
                                              <ColumnReference Database="[id-ba_common]" Schema="[common]" Table="[SystemDropDownList]" Alias="[s]" Column="Type" />
                                            </Identifier>
                                          </ScalarOperator>
                                          <ScalarOperator>
                                            <Identifier>
                                              <ColumnReference Column="@__type_1" />
                                            </Identifier>
                                          </ScalarOperator>
                                        </Compare>
                                      </ScalarOperator>
                                    </Predicate>
                                  </IndexScan>
                                </RelOp>
                              </Merge>
                            </RelOp>
                          </StreamAggregate>
                        </RelOp>
                        <RelOp AvgRowSize="551" EstimateCPU="0.0001581" EstimateIO="0.003125" EstimateRebinds="0.500001" EstimateRewinds="0" EstimatedExecutionMode="Row" EstimateRows="1" LogicalOp="Clustered Index Seek" NodeId="8" Parallel="false" PhysicalOp="Clustered Index Seek" EstimatedTotalSubtreeCost="0.00402234" TableCardinality="98387">
                          <OutputList>
                            <ColumnReference Database="[id-ba_common]" Schema="[common]" Table="[SystemDropDownList]" Alias="[s]" Column="LanguageEnglish" />
                            <ColumnReference Database="[id-ba_common]" Schema="[common]" Table="[SystemDropDownList]" Alias="[s]" Column="LanguageLocal" />
                            <ColumnReference Database="[id-ba_common]" Schema="[common]" Table="[SystemDropDownList]" Alias="[s]" Column="Description" />
                            <ColumnReference Database="[id-ba_common]" Schema="[common]" Table="[SystemDropDownList]" Alias="[s]" Column="SortNo" />
                            <ColumnReference Database="[id-ba_common]" Schema="[common]" Table="[SystemDropDownList]" Alias="[s]" Column="IsEnable" />
                            <ColumnReference Database="[id-ba_common]" Schema="[common]" Table="[SystemDropDownList]" Alias="[s]" Column="IsSystemGen" />
                            <ColumnReference Database="[id-ba_common]" Schema="[common]" Table="[SystemDropDownList]" Alias="[s]" Column="CreateUserNo" />
                            <ColumnReference Database="[id-ba_common]" Schema="[common]" Table="[SystemDropDownList]" Alias="[s]" Column="CreateTime" />
                            <ColumnReference Database="[id-ba_common]" Schema="[common]" Table="[SystemDropDownList]" Alias="[s]" Column="UpdateUserNo" />
                            <ColumnReference Database="[id-ba_common]" Schema="[common]" Table="[SystemDropDownList]" Alias="[s]" Column="UpdateTime" />
                          </OutputList>
                          <IndexScan Lookup="true" Ordered="true" ScanDirection="FORWARD" ForcedIndex="false" ForceSeek="false" ForceScan="false" NoExpandHint="false" Storage="RowStore">
                            <DefinedValues>
                              <DefinedValue>
                                <ColumnReference Database="[id-ba_common]" Schema="[common]" Table="[SystemDropDownList]" Alias="[s]" Column="LanguageEnglish" />
                              </DefinedValue>
                              <DefinedValue>
                                <ColumnReference Database="[id-ba_common]" Schema="[common]" Table="[SystemDropDownList]" Alias="[s]" Column="LanguageLocal" />
                              </DefinedValue>
                              <DefinedValue>
                                <ColumnReference Database="[id-ba_common]" Schema="[common]" Table="[SystemDropDownList]" Alias="[s]" Column="Description" />
                              </DefinedValue>
                              <DefinedValue>
                                <ColumnReference Database="[id-ba_common]" Schema="[common]" Table="[SystemDropDownList]" Alias="[s]" Column="SortNo" />
                              </DefinedValue>
                              <DefinedValue>
                                <ColumnReference Database="[id-ba_common]" Schema="[common]" Table="[SystemDropDownList]" Alias="[s]" Column="IsEnable" />
                              </DefinedValue>
                              <DefinedValue>
                                <ColumnReference Database="[id-ba_common]" Schema="[common]" Table="[SystemDropDownList]" Alias="[s]" Column="IsSystemGen" />
                              </DefinedValue>
                              <DefinedValue>
                                <ColumnReference Database="[id-ba_common]" Schema="[common]" Table="[SystemDropDownList]" Alias="[s]" Column="CreateUserNo" />
                              </DefinedValue>
                              <DefinedValue>
                                <ColumnReference Database="[id-ba_common]" Schema="[common]" Table="[SystemDropDownList]" Alias="[s]" Column="CreateTime" />
                              </DefinedValue>
                              <DefinedValue>
                                <ColumnReference Database="[id-ba_common]" Schema="[common]" Table="[SystemDropDownList]" Alias="[s]" Column="UpdateUserNo" />
                              </DefinedValue>
                              <DefinedValue>
                                <ColumnReference Database="[id-ba_common]" Schema="[common]" Table="[SystemDropDownList]" Alias="[s]" Column="UpdateTime" />
                              </DefinedValue>
                            </DefinedValues>
                            <Object Database="[id-ba_common]" Schema="[common]" Table="[SystemDropDownList]" Index="[PK_SystemDropDownList]" Alias="[s]" TableReferenceId="-1" IndexKind="Clustered" Storage="RowStore" />
                            <SeekPredicates>
                              <SeekPredicateNew>
                                <SeekKeys>
                                  <Prefix ScanType="EQ">
                                    <RangeColumns>
                                      <ColumnReference Database="[id-ba_common]" Schema="[common]" Table="[SystemDropDownList]" Alias="[s]" Column="Code" />
                                      <ColumnReference Database="[id-ba_common]" Schema="[common]" Table="[SystemDropDownList]" Alias="[s]" Column="Type" />
                                    </RangeColumns>
                                    <RangeExpressions>
                                      <ScalarOperator ScalarString="[id-ba_common].[common].[SystemDropDownList].[Code] as [s].[Code]">
                                        <Identifier>
                                          <ColumnReference Database="[id-ba_common]" Schema="[common]" Table="[SystemDropDownList]" Alias="[s]" Column="Code" />
                                        </Identifier>
                                      </ScalarOperator>
                                      <ScalarOperator ScalarString="[id-ba_common].[common].[SystemDropDownList].[Type] as [s].[Type]">
                                        <Identifier>
                                          <ColumnReference Database="[id-ba_common]" Schema="[common]" Table="[SystemDropDownList]" Alias="[s]" Column="Type" />
                                        </Identifier>
                                      </ScalarOperator>
                                    </RangeExpressions>
                                  </Prefix>
                                </SeekKeys>
                              </SeekPredicateNew>
                            </SeekPredicates>
                          </IndexScan>
                        </RelOp>
                      </NestedLoops>
                    </RelOp>
                  </Sort>
                </RelOp>
                <RelOp AvgRowSize="246" EstimateCPU="0.0001581" EstimateIO="0.003125" EstimateRebinds="0" EstimateRewinds="0" EstimatedExecutionMode="Row" EstimateRows="1" EstimatedRowsRead="1" LogicalOp="Clustered Index Seek" NodeId="9" Parallel="false" PhysicalOp="Clustered Index Seek" EstimatedTotalSubtreeCost="0.0032831" TableCardinality="97669">
                  <OutputList>
                    <ColumnReference Database="[id-ba_common]" Schema="[common]" Table="[SystemDropDownListI18n]" Alias="[s0]" Column="Code" />
                    <ColumnReference Database="[id-ba_common]" Schema="[common]" Table="[SystemDropDownListI18n]" Alias="[s0]" Column="Type" />
                    <ColumnReference Database="[id-ba_common]" Schema="[common]" Table="[SystemDropDownListI18n]" Alias="[s0]" Column="I18nCode" />
                    <ColumnReference Database="[id-ba_common]" Schema="[common]" Table="[SystemDropDownListI18n]" Alias="[s0]" Column="I18nValue" />
                  </OutputList>
                  <IndexScan Ordered="true" ScanDirection="FORWARD" ForcedIndex="false" ForceSeek="false" ForceScan="false" NoExpandHint="false" Storage="RowStore">
                    <DefinedValues>
                      <DefinedValue>
                        <ColumnReference Database="[id-ba_common]" Schema="[common]" Table="[SystemDropDownListI18n]" Alias="[s0]" Column="Code" />
                      </DefinedValue>
                      <DefinedValue>
                        <ColumnReference Database="[id-ba_common]" Schema="[common]" Table="[SystemDropDownListI18n]" Alias="[s0]" Column="Type" />
                      </DefinedValue>
                      <DefinedValue>
                        <ColumnReference Database="[id-ba_common]" Schema="[common]" Table="[SystemDropDownListI18n]" Alias="[s0]" Column="I18nCode" />
                      </DefinedValue>
                      <DefinedValue>
                        <ColumnReference Database="[id-ba_common]" Schema="[common]" Table="[SystemDropDownListI18n]" Alias="[s0]" Column="I18nValue" />
                      </DefinedValue>
                    </DefinedValues>
                    <Object Database="[id-ba_common]" Schema="[common]" Table="[SystemDropDownListI18n]" Index="[PK_SystemDropDownListI18nId]" Alias="[s0]" IndexKind="Clustered" Storage="RowStore" />
                    <SeekPredicates>
                      <SeekPredicateNew>
                        <SeekKeys>
                          <Prefix ScanType="EQ">
                            <RangeColumns>
                              <ColumnReference Database="[id-ba_common]" Schema="[common]" Table="[SystemDropDownListI18n]" Alias="[s0]" Column="Code" />
                              <ColumnReference Database="[id-ba_common]" Schema="[common]" Table="[SystemDropDownListI18n]" Alias="[s0]" Column="Type" />
                            </RangeColumns>
                            <RangeExpressions>
                              <ScalarOperator ScalarString="[id-ba_common].[common].[SystemDropDownList].[Code] as [s].[Code]">
                                <Identifier>
                                  <ColumnReference Database="[id-ba_common]" Schema="[common]" Table="[SystemDropDownList]" Alias="[s]" Column="Code" />
                                </Identifier>
                              </ScalarOperator>
                              <ScalarOperator ScalarString="[@__type_1]">
                                <Identifier>
                                  <ColumnReference Column="@__type_1" />
                                </Identifier>
                              </ScalarOperator>
                            </RangeExpressions>
                          </Prefix>
                        </SeekKeys>
                      </SeekPredicateNew>
                    </SeekPredicates>
                  </IndexScan>
                </RelOp>
              </NestedLoops>
            </RelOp>
          </QueryPlan>
        </StmtSimple>
      </Statements>
    </Batch>
  </BatchSequence>
</ShowPlanXML>