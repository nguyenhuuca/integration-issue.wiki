SQL
```sql
UPDATE dataset_management
SET dataset_status_id = ISNULL(
                                 (SELECT 1
                                  WHERE NOT EXISTS
                                      (SELECT TOP 1 1
                                       FROM ebu
                                       WHERE ordinal > 0)
                                    OR EXISTS
                                      (SELECT DISTINCT ec.ebu_id
                                       FROM ebu_cells ec
                                       INNER JOIN ebu e ON ec.ebu_id = e.id
                                       WHERE e.ordinal > 0
                                         AND (ec.cell_duplicate = 1
                                              OR ec.cell_invalid = 1
                                              OR ec.cell_missing = 1)) ), 2)
WHERE id = 3

UPDATE dataset_management
SET dataset_status_id = ISNULL(
                                 (SELECT 1
                                  WHERE (NOT EXISTS
                                           (SELECT TOP 1 1
                                            FROM functional_area_tags
                                            WHERE ordinal > 0)
                                         AND (EXISTS
                                                (SELECT TOP 1 1
                                                 FROM domain_setting ds
                                                 WHERE name = 'CORE_COMPONENTS'
                                                   AND value = 'true')
                                              OR EXISTS
                                                (SELECT TOP 1 1
                                                 FROM domain_setting ds
                                                 WHERE name = 'ROLES_AND_RIGHTS'
                                                   AND value = 'true')))
                                    OR EXISTS
                                      (SELECT DISTINCT fatc.area_id
                                       FROM functional_area_tag_cells fatc
                                       INNER JOIN functional_area_tags fat ON fatc.area_id = fat.id
                                       WHERE fat.ordinal > 0
                                         AND (fatc.cell_duplicate = 1
                                              OR fatc.cell_invalid = 1
                                              OR fatc.cell_missing = 1)) ) , 2)
WHERE id = 4

UPDATE dataset_management
SET dataset_status_id = ISNULL(
                                 (SELECT 1
                                  WHERE (NOT EXISTS
                                           (SELECT TOP 1 1
                                            FROM content_types)
                                         AND (EXISTS
                                                (SELECT TOP 1 1
                                                 FROM domain_setting ds
                                                 WHERE name = 'CORE_COMPONENTS'
                                                   AND value = 'true')
                                              OR EXISTS
                                                (SELECT TOP 1 1
                                                 FROM domain_setting ds
                                                 WHERE name = 'ROLES_AND_RIGHTS'
                                                   AND value = 'true')))
                                    OR EXISTS
                                      (SELECT DISTINCT ctc.type_id
                                       FROM content_type_cells ctc
                                       INNER JOIN content_types c ON ctc.type_id = c.id
                                       WHERE ctc.cell_duplicate = 1
                                         OR ctc.cell_invalid = 1
                                         OR ctc.cell_missing = 1)
                                    OR EXISTS
                                      (SELECT DISTINCT fatc.area_id
                                       FROM functional_area_tag_cells fatc
                                       INNER JOIN
                                         (SELECT DISTINCT area_id
                                          FROM content_type_functional_area ctfa
                                          INNER JOIN content_types ct ON ctfa.type_id = ct.id) AS ctf ON fatc.area_id = ctf.area_id
                                       WHERE fatc.cell_duplicate = 1
                                         OR fatc.cell_invalid = 1
                                         OR fatc.cell_missing = 1) ) , 2)
WHERE id = 5

UPDATE dataset_management
SET dataset_status_id = ISNULL(
                                 (SELECT 1
                                  WHERE NOT EXISTS
                                      (SELECT TOP 1 1
                                       FROM coversheet_templates)
                                    OR EXISTS
                                      (SELECT DISTINCT ct.id
                                       FROM coversheet_template_cells ctc
                                       INNER JOIN coversheet_templates ct ON ctc.coversheet_template_id = ct.id
                                       WHERE ctc.cell_duplicate = 1
                                         OR ctc.cell_invalid = 1
                                         OR ctc.cell_missing = 1)) , 2)
WHERE id = 6

UPDATE dataset_management
SET dataset_status_id = ISNULL(
                                 (SELECT 1
                                  WHERE NOT EXISTS
                                      (SELECT TOP 1 1
                                       FROM data_structures
                                       WHERE ordinal > 0)
                                    OR EXISTS
                                      (SELECT DISTINCT ds.id
                                       FROM data_structure_cells dsc
                                       INNER JOIN data_structures ds ON dsc.data_structure_id = ds.id
                                       AND ds.ordinal > 0
                                       WHERE dsc.cell_duplicate = 1
                                         OR dsc.cell_invalid = 1
                                         OR dsc.cell_missing = 1)) , 2)
WHERE id = 7

UPDATE dataset_management
SET dataset_status_id = ISNULL(
                                 (SELECT 1
                                  WHERE NOT EXISTS
                                      (SELECT TOP 1 1
                                       FROM document_workflows
                                       WHERE ordinal > 0)
                                    OR EXISTS
                                      (SELECT DISTINCT dw.id
                                       FROM document_workflow_cells dwc
                                       INNER JOIN document_workflows dw ON dwc.document_workflow_id = dw.id
                                       AND dw.ordinal > 0
                                       WHERE dwc.cell_duplicate = 1
                                         OR dwc.cell_invalid = 1
                                         OR dwc.cell_missing = 1)) , 2)
WHERE id = 8

UPDATE dataset_management
SET dataset_status_id = ISNULL(
                                 (SELECT 1
                                  WHERE NOT EXISTS
                                      (SELECT TOP 1 1
                                       FROM process_workflows
                                       WHERE ordinal > 0)
                                    OR EXISTS
                                      (SELECT DISTINCT pw.id
                                       FROM process_workflow_cells pwc
                                       INNER JOIN process_workflows pw ON pwc.process_workflow_id = pw.id
                                       AND pw.ordinal > 0
                                       WHERE pwc.cell_duplicate = 1
                                         OR pwc.cell_invalid = 1
                                         OR pwc.cell_missing = 1)) , 2)
WHERE id = 9

UPDATE dataset_management
SET dataset_status_id = ISNULL(
                                 (SELECT 1
                                  WHERE NOT EXISTS
                                      (SELECT TOP 1 1
                                       FROM vaults
                                       WHERE ordinal > 0)
                                    OR EXISTS
                                      (SELECT DISTINCT v.id
                                       FROM vault_cells vc
                                       INNER JOIN vaults v ON vc.vault_id = v.id
                                       AND v.ordinal > 0
                                       WHERE vc.cell_duplicate = 1
                                         OR vc.cell_invalid = 1
                                         OR vc.cell_missing = 1)
                                    OR EXISTS
                                      (SELECT DISTINCT lcc.life_cycle_id
                                       FROM life_cycle_cells lcc
                                       INNER JOIN
                                         (SELECT DISTINCT life_cycle_id
                                          FROM life_cycle_vault_phase lcvp
                                          INNER JOIN vaults v ON lcvp.vault_id = v.id
                                          AND v.ordinal > 0) AS lcp ON lcc.life_cycle_id = lcp.life_cycle_id
                                       INNER JOIN life_cycles lc ON lc.id = lcc. life_cycle_id
                                       AND lc.ordinal > 0
                                       WHERE lcc.cell_duplicate = 1
                                         OR lcc.cell_invalid = 1
                                         OR lcc.cell_missing = 1)) , 2)
WHERE id = 28

UPDATE dataset_management
SET dataset_status_id = ISNULL(
                                 (SELECT 1
                                  WHERE NOT EXISTS
                                      (SELECT TOP 1 1
                                       FROM life_cycles
                                       WHERE ordinal > 0
                                         AND (life_cycles.creation = 2
                                              OR life_cycles.inc = 1))
                                    OR EXISTS
                                      (SELECT DISTINCT lc.id
                                       FROM life_cycle_cells lcc
                                       INNER JOIN life_cycles lc ON lcc.life_cycle_id = lc.id
                                       WHERE lcc.cell_duplicate = 1
                                         OR lcc.cell_invalid = 1
                                         OR lcc.cell_missing = 1
                                         AND (lc.creation = 2
                                              OR lc.inc = 1)
                                         AND lc.ordinal > 0)
                                    OR EXISTS
                                      (SELECT DISTINCT vpptc.vault_template_id
                                       FROM vault_publishing_publish_template_cells vpptc
                                       INNER JOIN life_cycles lc ON vpptc.vault_template_id = lc.vault_publish_template_id
                                       INNER JOIN vault_publishing_publish_templates vppt ON vppt.id = vpptc.vault_template_id
                                       WHERE (vpptc.cell_duplicate = 1
                                              OR vpptc.cell_invalid = 1
                                              OR vpptc.cell_missing = 1
                                              OR vppt.ordinal < 0)
                                         AND (lc.creation = 2
                                              OR lc.inc = 1)
                                         AND lc.ordinal > 0)
                                    OR EXISTS
                                      (SELECT DISTINCT vpptc.vault_template_id
                                       FROM vault_publishing_native_template_cells vpptc
                                       INNER JOIN life_cycles lc ON vpptc.vault_template_id = lc.vault_native_template_id
                                       INNER JOIN vault_publishing_native_templates vppn ON vppn.id = vpptc.vault_template_id
                                       WHERE (vpptc.cell_duplicate = 1
                                              OR vpptc.cell_invalid = 1
                                              OR vpptc.cell_missing = 1
                                              OR vppn.ordinal < 0)
                                         AND (lc.creation = 2
                                              OR lc.inc = 1)
                                         AND lc.ordinal > 0)
                                    OR EXISTS
                                      (SELECT DISTINCT vc.vault_id
                                       FROM vault_cells vc
                                       INNER JOIN
                                         (SELECT DISTINCT vault_id
                                          FROM life_cycle_vault_phase lcvp
                                          INNER JOIN life_cycles lc ON lcvp.life_cycle_id = lc.id
                                          AND (lc.creation = 2
                                               OR lc.inc = 1)
                                          AND (lc.ordinal > 0)) AS lcp ON vc.vault_id = lcp.vault_id
                                       INNER JOIN vaults v ON v.id = vc.vault_id
                                       WHERE vc.cell_duplicate = 1
                                         OR vc.cell_invalid = 1
                                         OR vc.cell_missing = 1
                                         OR v.ordinal < 0)
                                    OR EXISTS
                                      (SELECT DISTINCT itcc.infocard_type_config_id
                                       FROM infocard_type_config_cells itcc
                                       INNER JOIN
                                         (SELECT DISTINCT ict_id
                                          FROM ict_life_cycle ict_lc
                                          INNER JOIN life_cycles lc ON ict_lc.life_cycle_id = lc.id
                                          AND (lc.creation = 2
                                               OR lc.inc = 1)
                                          AND lc.ordinal > 0) AS lcp ON itcc.infocard_type_config_id = lcp.ict_id
                                       INNER JOIN infocard_type_configs AS itc ON itcc.infocard_type_config_id = itc.id
                                       WHERE (itcc.cell_duplicate = 1
                                              OR itcc.cell_invalid = 1
                                              OR itcc.cell_missing = 1
                                              OR itc.ordinal < 0)
                                         AND (itc.creation = 2
                                              OR itc.inc = 1))) , 2)
WHERE id = 27

UPDATE dataset_management
SET dataset_status_id = ISNULL (
                                  (SELECT 1
                                   WHERE EXISTS
                                       (SELECT 1
                                        FROM general_settings
                                        WHERE name = 'Documents'
                                          AND is_active = 1)
                                     AND (NOT EXISTS
                                            (SELECT top 1 1
                                             FROM infocard_type_configs ict
                                             WHERE ict.infocard_type_category_id = 1
                                               AND (ict.creation = 2
                                                    OR ict.inc = 1))
                                          OR EXISTS
                                            (SELECT DISTINCT ict.id
                                             FROM infocard_type_config_cells ictc
                                             INNER JOIN infocard_type_configs ict ON ictc.infocard_type_config_id = ict.id
                                             WHERE ict.infocard_type_category_id = 1
                                               AND (cell_duplicate = 1
                                                    OR cell_invalid = 1
                                                    OR cell_missing = 1)
                                               AND (ict.creation = 2
                                                    OR ict.inc = 1) )
                                          OR EXISTS
                                            (SELECT DISTINCT ec.ebu_id
                                             FROM ebu_cells ec
                                             INNER JOIN
                                               (SELECT DISTINCT ebu_id
                                                FROM ict_ebu
                                                INNER JOIN infocard_type_configs ict ON ict_ebu.ict_id = ict.id
                                                WHERE ict.infocard_type_category_id = 1
                                                  AND (ict.creation = 2
                                                       OR ict.inc = 1) ) AS ie ON ec.ebu_id = ie.ebu_id
                                             INNER JOIN ebu e ON ec.ebu_id = e.id
                                             WHERE cell_duplicate = 1
                                               OR cell_invalid = 1
                                               OR cell_missing = 1
                                               OR e.ordinal < 0)
                                          OR EXISTS
                                            (SELECT DISTINCT cfict.custom_field_id
                                             FROM custom_field_cells cfs
                                             INNER JOIN
                                               (SELECT DISTINCT custom_field_id
                                                FROM custom_field_ict cfi
                                                INNER JOIN infocard_type_configs ict ON cfi.ict_id = ict.id
                                                WHERE ict.infocard_type_category_id = 1
                                                  AND (ict.creation = 2
                                                       OR ict.inc = 1) ) AS cfict ON cfs.custom_field_id = cfict.custom_field_id
                                             INNER JOIN custom_fields cf ON cf.id = cfs.custom_field_id
                                             WHERE cell_duplicate = 1
                                               OR cell_invalid = 1
                                               OR cell_missing = 1
                                               OR cf.ordinal < 0)
                                          OR EXISTS
                                            (SELECT DISTINCT ictlc.life_cycle_id
                                             FROM life_cycle_cells lcs
                                             INNER JOIN
                                               (SELECT DISTINCT life_cycle_id
                                                FROM ict_life_cycle ilc
                                                INNER JOIN infocard_type_configs ict ON ilc.ict_id = ict.id
                                                WHERE ict.infocard_type_category_id = 1
                                                  AND (ict.creation = 2
                                                       OR ict.inc = 1) ) AS ictlc ON lcs.life_cycle_id = ictlc.life_cycle_id
                                             INNER JOIN life_cycles lc ON lc.id = lcs.life_cycle_id
                                             WHERE (cell_duplicate = 1
                                                    OR cell_invalid = 1
                                                    OR cell_missing = 1
                                                    OR lc.ordinal < 0)
                                               AND (lc.creation = 2
                                                    OR lc.inc = 1))
                                          OR EXISTS
                                            (SELECT DISTINCT ictns.number_id
                                             FROM ict_number_series_cells ictns
                                             INNER JOIN
                                               (SELECT DISTINCT template_number_id
                                                FROM infocard_type_configs ict
                                                WHERE template_number_id IS NOT NULL
                                                  AND infocard_type_category_id = 1
                                                  AND (ict.creation = 2
                                                       OR ict.inc = 1) ) AS nsids ON ictns.number_id = nsids.template_number_id
                                             INNER JOIN ict_number_series ns ON ns.id = ictns.number_id
                                             WHERE (cell_duplicate = 1
                                                    OR cell_invalid = 1
                                                    OR cell_missing = 1
                                                    OR ns.ordinal < 0)
                                               AND (ns.creation = 2
                                                    OR ns.inc = 1))
                                          OR EXISTS
                                            (SELECT DISTINCT ictns.number_id
                                             FROM ict_number_series_cells ictns
                                             INNER JOIN
                                               (SELECT DISTINCT course_number_id
                                                FROM infocard_type_configs ict
                                                WHERE course_number_id IS NOT NULL
                                                  AND infocard_type_category_id = 1
                                                  AND (ict.creation = 2
                                                       OR ict.inc = 1) ) AS nsids ON ictns.number_id = nsids.course_number_id
                                             INNER JOIN ict_number_series ns ON ns.id = ictns.number_id
                                             WHERE (cell_duplicate = 1
                                                    OR cell_invalid = 1
                                                    OR cell_missing = 1
                                                    OR ns.ordinal < 0)
                                               AND (ns.creation = 2
                                                    OR ns.inc = 1))
                                          OR EXISTS
                                            (SELECT DISTINCT ptids.packet_type_id
                                             FROM packet_type_cells pt
                                             INNER JOIN
                                               (SELECT DISTINCT packet_type_id
                                                FROM infocard_type_configs ict
                                                WHERE packet_type_id IS NOT NULL
                                                  AND infocard_type_category_id = 1
                                                  AND (ict.creation = 2
                                                       OR ict.inc = 1) ) AS ptids ON pt.packet_type_id = ptids.packet_type_id
                                             INNER JOIN packet_types pts ON pts.id = pt.packet_type_id
                                             WHERE cell_duplicate = 1
                                               OR cell_invalid = 1
                                               OR cell_missing = 1
                                               OR pts.ordinal < 0)
                                          OR EXISTS
                                            (SELECT DISTINCT ictmr.manual_role_id
                                             FROM manually_role_cells mrc
                                             INNER JOIN
                                               (SELECT DISTINCT manual_role_id
                                                FROM ict_ds_role idr
                                                INNER JOIN infocard_type_configs ict ON idr.ict_id = ict.id
                                                WHERE idr.auto_role_id IS NULL
                                                  AND ict.infocard_type_category_id = 1
                                                  AND (ict.creation = 2
                                                       OR ict.inc = 1) ) AS ictmr ON mrc.manually_role_id = ictmr.manual_role_id
                                             INNER JOIN manually_roles mr ON mr.id = mrc.manually_role_id
                                             WHERE cell_duplicate = 1
                                               OR cell_invalid = 1
                                               OR cell_missing = 1
                                               OR mr.ordinal < 0)) ), 2)
WHERE id = 18

UPDATE dataset_management
SET dataset_status_id = ISNULL (
                                  (SELECT 1
                                   WHERE EXISTS
                                       (SELECT 1
                                        FROM general_settings
                                        WHERE name = 'Documents'
                                          AND is_active = 1)
                                     AND (NOT EXISTS
                                            (SELECT top 1 1
                                             FROM infocard_type_configs ict
                                             WHERE ict.infocard_type_category_id = 2
                                               AND (ict.creation = 2
                                                    OR ict.inc = 1))
                                          OR EXISTS
                                            (SELECT DISTINCT ict.id
                                             FROM infocard_type_config_cells ictc
                                             INNER JOIN infocard_type_configs ict ON ictc.infocard_type_config_id = ict.id
                                             WHERE ict.infocard_type_category_id = 2
                                               AND (cell_duplicate = 1
                                                    OR cell_invalid = 1
                                                    OR cell_missing = 1)
                                               AND (ict.creation = 2
                                                    OR ict.inc = 1) )
                                          OR EXISTS
                                            (SELECT DISTINCT ec.ebu_id
                                             FROM ebu_cells ec
                                             INNER JOIN
                                               (SELECT DISTINCT ebu_id
                                                FROM ict_ebu
                                                INNER JOIN infocard_type_configs ict ON ict_ebu.ict_id = ict.id
                                                WHERE ict.infocard_type_category_id = 2
                                                  AND (ict.creation = 2
                                                       OR ict.inc = 1) ) AS ie ON ec.ebu_id = ie.ebu_id
                                             INNER JOIN ebu e ON ec.ebu_id = e.id
                                             WHERE cell_duplicate = 1
                                               OR cell_invalid = 1
                                               OR cell_missing = 1
                                               OR e.ordinal < 0)
                                          OR EXISTS
                                            (SELECT DISTINCT cfict.custom_field_id
                                             FROM custom_field_cells cfs
                                             INNER JOIN
                                               (SELECT DISTINCT custom_field_id
                                                FROM custom_field_ict cfi
                                                INNER JOIN infocard_type_configs ict ON cfi.ict_id = ict.id
                                                WHERE ict.infocard_type_category_id = 2
                                                  AND (ict.creation = 2
                                                       OR ict.inc = 1) ) AS cfict ON cfs.custom_field_id = cfict.custom_field_id
                                             INNER JOIN custom_fields cf ON cf.id = cfs.custom_field_id
                                             WHERE cell_duplicate = 1
                                               OR cell_invalid = 1
                                               OR cell_missing = 1
                                               OR cf.ordinal < 0)
                                          OR EXISTS
                                            (SELECT DISTINCT ictlc.life_cycle_id
                                             FROM life_cycle_cells lcs
                                             INNER JOIN
                                               (SELECT DISTINCT life_cycle_id
                                                FROM ict_life_cycle ilc
                                                INNER JOIN infocard_type_configs ict ON ilc.ict_id = ict.id
                                                WHERE ict.infocard_type_category_id = 2
                                                  AND (ict.creation = 2
                                                       OR ict.inc = 1) ) AS ictlc ON lcs.life_cycle_id = ictlc.life_cycle_id
                                             INNER JOIN life_cycles lc ON lc.id = lcs.life_cycle_id
                                             WHERE (cell_duplicate = 1
                                                    OR cell_invalid = 1
                                                    OR cell_missing = 1
                                                    OR lc.ordinal < 0)
                                               AND (lc.creation = 2
                                                    OR lc.inc = 1))
                                          OR EXISTS
                                            (SELECT DISTINCT ictns.number_id
                                             FROM ict_number_series_cells ictns
                                             INNER JOIN
                                               (SELECT DISTINCT template_number_id
                                                FROM infocard_type_configs ict
                                                WHERE template_number_id IS NOT NULL
                                                  AND infocard_type_category_id = 2
                                                  AND (ict.creation = 2
                                                       OR ict.inc = 1) ) AS nsids ON ictns.number_id = nsids.template_number_id
                                             INNER JOIN ict_number_series ns ON ns.id = ictns.number_id
                                             WHERE (cell_duplicate = 1
                                                    OR cell_invalid = 1
                                                    OR cell_missing = 1
                                                    OR ns.ordinal < 0)
                                               AND (ns.creation = 2
                                                    OR ns.inc = 1))
                                          OR EXISTS
                                            (SELECT DISTINCT ictns.number_id
                                             FROM ict_number_series_cells ictns
                                             INNER JOIN
                                               (SELECT DISTINCT course_number_id
                                                FROM infocard_type_configs ict
                                                WHERE course_number_id IS NOT NULL
                                                  AND infocard_type_category_id = 2
                                                  AND (ict.creation = 2
                                                       OR ict.inc = 1) ) AS nsids ON ictns.number_id = nsids.course_number_id
                                             INNER JOIN ict_number_series ns ON ns.id = ictns.number_id
                                             WHERE (cell_duplicate = 1
                                                    OR cell_invalid = 1
                                                    OR cell_missing = 1
                                                    OR ns.ordinal < 0)
                                               AND (ns.creation = 2
                                                    OR ns.inc = 1))
                                          OR EXISTS
                                            (SELECT DISTINCT ptids.packet_type_id
                                             FROM packet_type_cells pt
                                             INNER JOIN
                                               (SELECT DISTINCT packet_type_id
                                                FROM infocard_type_configs ict
                                                WHERE packet_type_id IS NOT NULL
                                                  AND infocard_type_category_id = 2
                                                  AND (ict.creation = 2
                                                       OR ict.inc = 1) ) AS ptids ON pt.packet_type_id = ptids.packet_type_id
                                             INNER JOIN packet_types pts ON pts.id = pt.packet_type_id
                                             WHERE cell_duplicate = 1
                                               OR cell_invalid = 1
                                               OR cell_missing = 1
                                               OR pts.ordinal < 0)
                                          OR EXISTS
                                            (SELECT DISTINCT ictmr.manual_role_id
                                             FROM manually_role_cells mrc
                                             INNER JOIN
                                               (SELECT DISTINCT manual_role_id
                                                FROM ict_ds_role idr
                                                INNER JOIN infocard_type_configs ict ON idr.ict_id = ict.id
                                                WHERE idr.auto_role_id IS NULL
                                                  AND ict.infocard_type_category_id = 2
                                                  AND (ict.creation = 2
                                                       OR ict.inc = 1) ) AS ictmr ON mrc.manually_role_id = ictmr.manual_role_id
                                             INNER JOIN manually_roles mr ON mr.id = mrc.manually_role_id
                                             WHERE cell_duplicate = 1
                                               OR cell_invalid = 1
                                               OR cell_missing = 1
                                               OR mr.ordinal < 0)) ), 2)
WHERE id = 19

UPDATE dataset_management
SET dataset_status_id = ISNULL (
                                  (SELECT 1
                                   WHERE EXISTS
                                       (SELECT 1
                                        FROM general_settings
                                        WHERE name = 'Documents'
                                          AND is_active = 1)
                                     AND (NOT EXISTS
                                            (SELECT top 1 1
                                             FROM infocard_type_configs ict
                                             WHERE ict.infocard_type_category_id = 3
                                               AND (ict.creation = 2
                                                    OR ict.inc = 1))
                                          OR EXISTS
                                            (SELECT DISTINCT ict.id
                                             FROM infocard_type_config_cells ictc
                                             INNER JOIN infocard_type_configs ict ON ictc.infocard_type_config_id = ict.id
                                             WHERE ict.infocard_type_category_id = 3
                                               AND (cell_duplicate = 1
                                                    OR cell_invalid = 1
                                                    OR cell_missing = 1)
                                               AND (ict.creation = 2
                                                    OR ict.inc = 1) )
                                          OR EXISTS
                                            (SELECT DISTINCT ec.ebu_id
                                             FROM ebu_cells ec
                                             INNER JOIN
                                               (SELECT DISTINCT ebu_id
                                                FROM ict_ebu
                                                INNER JOIN infocard_type_configs ict ON ict_ebu.ict_id = ict.id
                                                WHERE ict.infocard_type_category_id = 3
                                                  AND (ict.creation = 2
                                                       OR ict.inc = 1) ) AS ie ON ec.ebu_id = ie.ebu_id
                                             INNER JOIN ebu e ON ec.ebu_id = e.id
                                             WHERE cell_duplicate = 1
                                               OR cell_invalid = 1
                                               OR cell_missing = 1
                                               OR e.ordinal < 0)
                                          OR EXISTS
                                            (SELECT DISTINCT cfict.custom_field_id
                                             FROM custom_field_cells cfs
                                             INNER JOIN
                                               (SELECT DISTINCT custom_field_id
                                                FROM custom_field_ict cfi
                                                INNER JOIN infocard_type_configs ict ON cfi.ict_id = ict.id
                                                WHERE ict.infocard_type_category_id = 3
                                                  AND (ict.creation = 2
                                                       OR ict.inc = 1) ) AS cfict ON cfs.custom_field_id = cfict.custom_field_id
                                             INNER JOIN custom_fields cf ON cf.id = cfs.custom_field_id
                                             WHERE cell_duplicate = 1
                                               OR cell_invalid = 1
                                               OR cell_missing = 1
                                               OR cf.ordinal < 0)
                                          OR EXISTS
                                            (SELECT DISTINCT ictlc.life_cycle_id
                                             FROM life_cycle_cells lcs
                                             INNER JOIN
                                               (SELECT DISTINCT life_cycle_id
                                                FROM ict_life_cycle ilc
                                                INNER JOIN infocard_type_configs ict ON ilc.ict_id = ict.id
                                                WHERE ict.infocard_type_category_id = 3
                                                  AND (ict.creation = 2
                                                       OR ict.inc = 1) ) AS ictlc ON lcs.life_cycle_id = ictlc.life_cycle_id
                                             INNER JOIN life_cycles lc ON lc.id = lcs.life_cycle_id
                                             WHERE (cell_duplicate = 1
                                                    OR cell_invalid = 1
                                                    OR cell_missing = 1
                                                    OR lc.ordinal < 0)
                                               AND (lc.creation = 2
                                                    OR lc.inc = 1))
                                          OR EXISTS
                                            (SELECT DISTINCT ictns.number_id
                                             FROM ict_number_series_cells ictns
                                             INNER JOIN
                                               (SELECT DISTINCT template_number_id
                                                FROM infocard_type_configs ict
                                                WHERE template_number_id IS NOT NULL
                                                  AND infocard_type_category_id = 3
                                                  AND (ict.creation = 2
                                                       OR ict.inc = 1) ) AS nsids ON ictns.number_id = nsids.template_number_id
                                             INNER JOIN ict_number_series ns ON ns.id = ictns.number_id
                                             WHERE (cell_duplicate = 1
                                                    OR cell_invalid = 1
                                                    OR cell_missing = 1
                                                    OR ns.ordinal < 0)
                                               AND (ns.creation = 2
                                                    OR ns.inc = 1))
                                          OR EXISTS
                                            (SELECT DISTINCT ictns.number_id
                                             FROM ict_number_series_cells ictns
                                             INNER JOIN
                                               (SELECT DISTINCT course_number_id
                                                FROM infocard_type_configs ict
                                                WHERE course_number_id IS NOT NULL
                                                  AND infocard_type_category_id = 3
                                                  AND (ict.creation = 2
                                                       OR ict.inc = 1) ) AS nsids ON ictns.number_id = nsids.course_number_id
                                             INNER JOIN ict_number_series ns ON ns.id = ictns.number_id
                                             WHERE (cell_duplicate = 1
                                                    OR cell_invalid = 1
                                                    OR cell_missing = 1
                                                    OR ns.ordinal < 0)
                                               AND (ns.creation = 2
                                                    OR ns.inc = 1))
                                          OR EXISTS
                                            (SELECT DISTINCT ptids.packet_type_id
                                             FROM packet_type_cells pt
                                             INNER JOIN
                                               (SELECT DISTINCT packet_type_id
                                                FROM infocard_type_configs ict
                                                WHERE packet_type_id IS NOT NULL
                                                  AND infocard_type_category_id = 3
                                                  AND (ict.creation = 2
                                                       OR ict.inc = 1) ) AS ptids ON pt.packet_type_id = ptids.packet_type_id
                                             INNER JOIN packet_types pts ON pts.id = pt.packet_type_id
                                             WHERE cell_duplicate = 1
                                               OR cell_invalid = 1
                                               OR cell_missing = 1
                                               OR pts.ordinal < 0)
                                          OR EXISTS
                                            (SELECT DISTINCT ictmr.manual_role_id
                                             FROM manually_role_cells mrc
                                             INNER JOIN
                                               (SELECT DISTINCT manual_role_id
                                                FROM ict_ds_role idr
                                                INNER JOIN infocard_type_configs ict ON idr.ict_id = ict.id
                                                WHERE idr.auto_role_id IS NULL
                                                  AND ict.infocard_type_category_id = 3
                                                  AND (ict.creation = 2
                                                       OR ict.inc = 1) ) AS ictmr ON mrc.manually_role_id = ictmr.manual_role_id
                                             INNER JOIN manually_roles mr ON mr.id = mrc.manually_role_id
                                             WHERE cell_duplicate = 1
                                               OR cell_invalid = 1
                                               OR cell_missing = 1
                                               OR mr.ordinal < 0)) ), 2)
WHERE id = 20

UPDATE dataset_management
SET dataset_status_id = ISNULL (
                                  (SELECT 1
                                   WHERE EXISTS
                                       (SELECT 1
                                        FROM general_settings
                                        WHERE name = 'Training'
                                          AND is_active = 1)
                                     AND (NOT EXISTS
                                            (SELECT top 1 1
                                             FROM infocard_type_configs ict
                                             WHERE ict.infocard_type_category_id = 4
                                               AND (ict.creation = 2
                                                    OR ict.inc = 1))
                                          OR EXISTS
                                            (SELECT DISTINCT ict.id
                                             FROM infocard_type_config_cells ictc
                                             INNER JOIN infocard_type_configs ict ON ictc.infocard_type_config_id = ict.id
                                             WHERE ict.infocard_type_category_id = 4
                                               AND (cell_duplicate = 1
                                                    OR cell_invalid = 1
                                                    OR cell_missing = 1)
                                               AND (ict.creation = 2
                                                    OR ict.inc = 1) )
                                          OR EXISTS
                                            (SELECT DISTINCT ec.ebu_id
                                             FROM ebu_cells ec
                                             INNER JOIN
                                               (SELECT DISTINCT ebu_id
                                                FROM ict_ebu
                                                INNER JOIN infocard_type_configs ict ON ict_ebu.ict_id = ict.id
                                                WHERE ict.infocard_type_category_id = 4
                                                  AND (ict.creation = 2
                                                       OR ict.inc = 1) ) AS ie ON ec.ebu_id = ie.ebu_id
                                             INNER JOIN ebu e ON ec.ebu_id = e.id
                                             WHERE cell_duplicate = 1
                                               OR cell_invalid = 1
                                               OR cell_missing = 1
                                               OR e.ordinal < 0)
                                          OR EXISTS
                                            (SELECT DISTINCT cfict.custom_field_id
                                             FROM custom_field_cells cfs
                                             INNER JOIN
                                               (SELECT DISTINCT custom_field_id
                                                FROM custom_field_ict cfi
                                                INNER JOIN infocard_type_configs ict ON cfi.ict_id = ict.id
                                                WHERE ict.infocard_type_category_id = 4
                                                  AND (ict.creation = 2
                                                       OR ict.inc = 1) ) AS cfict ON cfs.custom_field_id = cfict.custom_field_id
                                             INNER JOIN custom_fields cf ON cf.id = cfs.custom_field_id
                                             WHERE cell_duplicate = 1
                                               OR cell_invalid = 1
                                               OR cell_missing = 1
                                               OR cf.ordinal < 0)
                                          OR EXISTS
                                            (SELECT DISTINCT ictlc.life_cycle_id
                                             FROM life_cycle_cells lcs
                                             INNER JOIN
                                               (SELECT DISTINCT life_cycle_id
                                                FROM ict_life_cycle ilc
                                                INNER JOIN infocard_type_configs ict ON ilc.ict_id = ict.id
                                                WHERE ict.infocard_type_category_id = 4
                                                  AND (ict.creation = 2
                                                       OR ict.inc = 1) ) AS ictlc ON lcs.life_cycle_id = ictlc.life_cycle_id
                                             INNER JOIN life_cycles lc ON lc.id = lcs.life_cycle_id
                                             WHERE (cell_duplicate = 1
                                                    OR cell_invalid = 1
                                                    OR cell_missing = 1
                                                    OR lc.ordinal < 0)
                                               AND (lc.creation = 2
                                                    OR lc.inc = 1))
                                          OR EXISTS
                                            (SELECT DISTINCT ictns.number_id
                                             FROM ict_number_series_cells ictns
                                             INNER JOIN
                                               (SELECT DISTINCT template_number_id
                                                FROM infocard_type_configs ict
                                                WHERE template_number_id IS NOT NULL
                                                  AND infocard_type_category_id = 4
                                                  AND (ict.creation = 2
                                                       OR ict.inc = 1) ) AS nsids ON ictns.number_id = nsids.template_number_id
                                             INNER JOIN ict_number_series ns ON ns.id = ictns.number_id
                                             WHERE (cell_duplicate = 1
                                                    OR cell_invalid = 1
                                                    OR cell_missing = 1
                                                    OR ns.ordinal < 0)
                                               AND (ns.creation = 2
                                                    OR ns.inc = 1))
                                          OR EXISTS
                                            (SELECT DISTINCT ictns.number_id
                                             FROM ict_number_series_cells ictns
                                             INNER JOIN
                                               (SELECT DISTINCT course_number_id
                                                FROM infocard_type_configs ict
                                                WHERE course_number_id IS NOT NULL
                                                  AND infocard_type_category_id = 4
                                                  AND (ict.creation = 2
                                                       OR ict.inc = 1) ) AS nsids ON ictns.number_id = nsids.course_number_id
                                             INNER JOIN ict_number_series ns ON ns.id = ictns.number_id
                                             WHERE (cell_duplicate = 1
                                                    OR cell_invalid = 1
                                                    OR cell_missing = 1
                                                    OR ns.ordinal < 0)
                                               AND (ns.creation = 2
                                                    OR ns.inc = 1))
                                          OR EXISTS
                                            (SELECT DISTINCT ptids.packet_type_id
                                             FROM packet_type_cells pt
                                             INNER JOIN
                                               (SELECT DISTINCT packet_type_id
                                                FROM infocard_type_configs ict
                                                WHERE packet_type_id IS NOT NULL
                                                  AND infocard_type_category_id = 4
                                                  AND (ict.creation = 2
                                                       OR ict.inc = 1) ) AS ptids ON pt.packet_type_id = ptids.packet_type_id
                                             INNER JOIN packet_types pts ON pts.id = pt.packet_type_id
                                             WHERE cell_duplicate = 1
                                               OR cell_invalid = 1
                                               OR cell_missing = 1
                                               OR pts.ordinal < 0)
                                          OR EXISTS
                                            (SELECT DISTINCT ictmr.manual_role_id
                                             FROM manually_role_cells mrc
                                             INNER JOIN
                                               (SELECT DISTINCT manual_role_id
                                                FROM ict_ds_role idr
                                                INNER JOIN infocard_type_configs ict ON idr.ict_id = ict.id
                                                WHERE idr.auto_role_id IS NULL
                                                  AND ict.infocard_type_category_id = 4
                                                  AND (ict.creation = 2
                                                       OR ict.inc = 1) ) AS ictmr ON mrc.manually_role_id = ictmr.manual_role_id
                                             INNER JOIN manually_roles mr ON mr.id = mrc.manually_role_id
                                             WHERE cell_duplicate = 1
                                               OR cell_invalid = 1
                                               OR cell_missing = 1
                                               OR mr.ordinal < 0)) ), 2)
WHERE id = 22

UPDATE dataset_management
SET dataset_status_id = ISNULL (
                                  (SELECT 1
                                   WHERE EXISTS
                                       (SELECT 1
                                        FROM general_settings
                                        WHERE name = 'Training'
                                          AND is_active = 1)
                                     AND (NOT EXISTS
                                            (SELECT top 1 1
                                             FROM infocard_type_configs ict
                                             WHERE ict.infocard_type_category_id = 5
                                               AND (ict.creation = 2
                                                    OR ict.inc = 1))
                                          OR EXISTS
                                            (SELECT DISTINCT ict.id
                                             FROM infocard_type_config_cells ictc
                                             INNER JOIN infocard_type_configs ict ON ictc.infocard_type_config_id = ict.id
                                             WHERE ict.infocard_type_category_id = 5
                                               AND (cell_duplicate = 1
                                                    OR cell_invalid = 1
                                                    OR cell_missing = 1)
                                               AND (ict.creation = 2
                                                    OR ict.inc = 1) )
                                          OR EXISTS
                                            (SELECT DISTINCT ec.ebu_id
                                             FROM ebu_cells ec
                                             INNER JOIN
                                               (SELECT DISTINCT ebu_id
                                                FROM ict_ebu
                                                INNER JOIN infocard_type_configs ict ON ict_ebu.ict_id = ict.id
                                                WHERE ict.infocard_type_category_id = 5
                                                  AND (ict.creation = 2
                                                       OR ict.inc = 1) ) AS ie ON ec.ebu_id = ie.ebu_id
                                             INNER JOIN ebu e ON ec.ebu_id = e.id
                                             WHERE cell_duplicate = 1
                                               OR cell_invalid = 1
                                               OR cell_missing = 1
                                               OR e.ordinal < 0)
                                          OR EXISTS
                                            (SELECT DISTINCT cfict.custom_field_id
                                             FROM custom_field_cells cfs
                                             INNER JOIN
                                               (SELECT DISTINCT custom_field_id
                                                FROM custom_field_ict cfi
                                                INNER JOIN infocard_type_configs ict ON cfi.ict_id = ict.id
                                                WHERE ict.infocard_type_category_id = 5
                                                  AND (ict.creation = 2
                                                       OR ict.inc = 1) ) AS cfict ON cfs.custom_field_id = cfict.custom_field_id
                                             INNER JOIN custom_fields cf ON cf.id = cfs.custom_field_id
                                             WHERE cell_duplicate = 1
                                               OR cell_invalid = 1
                                               OR cell_missing = 1
                                               OR cf.ordinal < 0)
                                          OR EXISTS
                                            (SELECT DISTINCT ictlc.life_cycle_id
                                             FROM life_cycle_cells lcs
                                             INNER JOIN
                                               (SELECT DISTINCT life_cycle_id
                                                FROM ict_life_cycle ilc
                                                INNER JOIN infocard_type_configs ict ON ilc.ict_id = ict.id
                                                WHERE ict.infocard_type_category_id = 5
                                                  AND (ict.creation = 2
                                                       OR ict.inc = 1) ) AS ictlc ON lcs.life_cycle_id = ictlc.life_cycle_id
                                             INNER JOIN life_cycles lc ON lc.id = lcs.life_cycle_id
                                             WHERE (cell_duplicate = 1
                                                    OR cell_invalid = 1
                                                    OR cell_missing = 1
                                                    OR lc.ordinal < 0)
                                               AND (lc.creation = 2
                                                    OR lc.inc = 1))
                                          OR EXISTS
                                            (SELECT DISTINCT ictns.number_id
                                             FROM ict_number_series_cells ictns
                                             INNER JOIN
                                               (SELECT DISTINCT template_number_id
                                                FROM infocard_type_configs ict
                                                WHERE template_number_id IS NOT NULL
                                                  AND infocard_type_category_id = 5
                                                  AND (ict.creation = 2
                                                       OR ict.inc = 1) ) AS nsids ON ictns.number_id = nsids.template_number_id
                                             INNER JOIN ict_number_series ns ON ns.id = ictns.number_id
                                             WHERE (cell_duplicate = 1
                                                    OR cell_invalid = 1
                                                    OR cell_missing = 1
                                                    OR ns.ordinal < 0)
                                               AND (ns.creation = 2
                                                    OR ns.inc = 1))
                                          OR EXISTS
                                            (SELECT DISTINCT ictns.number_id
                                             FROM ict_number_series_cells ictns
                                             INNER JOIN
                                               (SELECT DISTINCT course_number_id
                                                FROM infocard_type_configs ict
                                                WHERE course_number_id IS NOT NULL
                                                  AND infocard_type_category_id = 5
                                                  AND (ict.creation = 2
                                                       OR ict.inc = 1) ) AS nsids ON ictns.number_id = nsids.course_number_id
                                             INNER JOIN ict_number_series ns ON ns.id = ictns.number_id
                                             WHERE (cell_duplicate = 1
                                                    OR cell_invalid = 1
                                                    OR cell_missing = 1
                                                    OR ns.ordinal < 0)
                                               AND (ns.creation = 2
                                                    OR ns.inc = 1))
                                          OR EXISTS
                                            (SELECT DISTINCT ptids.packet_type_id
                                             FROM packet_type_cells pt
                                             INNER JOIN
                                               (SELECT DISTINCT packet_type_id
                                                FROM infocard_type_configs ict
                                                WHERE packet_type_id IS NOT NULL
                                                  AND infocard_type_category_id = 5
                                                  AND (ict.creation = 2
                                                       OR ict.inc = 1) ) AS ptids ON pt.packet_type_id = ptids.packet_type_id
                                             INNER JOIN packet_types pts ON pts.id = pt.packet_type_id
                                             WHERE cell_duplicate = 1
                                               OR cell_invalid = 1
                                               OR cell_missing = 1
                                               OR pts.ordinal < 0)
                                          OR EXISTS
                                            (SELECT DISTINCT ictmr.manual_role_id
                                             FROM manually_role_cells mrc
                                             INNER JOIN
                                               (SELECT DISTINCT manual_role_id
                                                FROM ict_ds_role idr
                                                INNER JOIN infocard_type_configs ict ON idr.ict_id = ict.id
                                                WHERE idr.auto_role_id IS NULL
                                                  AND ict.infocard_type_category_id = 5
                                                  AND (ict.creation = 2
                                                       OR ict.inc = 1) ) AS ictmr ON mrc.manually_role_id = ictmr.manual_role_id
                                             INNER JOIN manually_roles mr ON mr.id = mrc.manually_role_id
                                             WHERE cell_duplicate = 1
                                               OR cell_invalid = 1
                                               OR cell_missing = 1
                                               OR mr.ordinal < 0)) ), 2)
WHERE id = 24

UPDATE dataset_management
SET dataset_status_id = ISNULL (
                                  (SELECT 1
                                   WHERE EXISTS
                                       (SELECT 1
                                        FROM general_settings
                                        WHERE name = 'Training'
                                          AND is_active = 1)
                                     AND (NOT EXISTS
                                            (SELECT top 1 1
                                             FROM infocard_type_configs ict
                                             WHERE ict.infocard_type_category_id = 6
                                               AND (ict.creation = 2
                                                    OR ict.inc = 1))
                                          OR EXISTS
                                            (SELECT DISTINCT ict.id
                                             FROM infocard_type_config_cells ictc
                                             INNER JOIN infocard_type_configs ict ON ictc.infocard_type_config_id = ict.id
                                             WHERE ict.infocard_type_category_id = 6
                                               AND (cell_duplicate = 1
                                                    OR cell_invalid = 1
                                                    OR cell_missing = 1)
                                               AND (ict.creation = 2
                                                    OR ict.inc = 1) )
                                          OR EXISTS
                                            (SELECT DISTINCT ec.ebu_id
                                             FROM ebu_cells ec
                                             INNER JOIN
                                               (SELECT DISTINCT ebu_id
                                                FROM ict_ebu
                                                INNER JOIN infocard_type_configs ict ON ict_ebu.ict_id = ict.id
                                                WHERE ict.infocard_type_category_id = 6
                                                  AND (ict.creation = 2
                                                       OR ict.inc = 1) ) AS ie ON ec.ebu_id = ie.ebu_id
                                             INNER JOIN ebu e ON ec.ebu_id = e.id
                                             WHERE cell_duplicate = 1
                                               OR cell_invalid = 1
                                               OR cell_missing = 1
                                               OR e.ordinal < 0)
                                          OR EXISTS
                                            (SELECT DISTINCT cfict.custom_field_id
                                             FROM custom_field_cells cfs
                                             INNER JOIN
                                               (SELECT DISTINCT custom_field_id
                                                FROM custom_field_ict cfi
                                                INNER JOIN infocard_type_configs ict ON cfi.ict_id = ict.id
                                                WHERE ict.infocard_type_category_id = 6
                                                  AND (ict.creation = 2
                                                       OR ict.inc = 1) ) AS cfict ON cfs.custom_field_id = cfict.custom_field_id
                                             INNER JOIN custom_fields cf ON cf.id = cfs.custom_field_id
                                             WHERE cell_duplicate = 1
                                               OR cell_invalid = 1
                                               OR cell_missing = 1
                                               OR cf.ordinal < 0)
                                          OR EXISTS
                                            (SELECT DISTINCT ictlc.life_cycle_id
                                             FROM life_cycle_cells lcs
                                             INNER JOIN
                                               (SELECT DISTINCT life_cycle_id
                                                FROM ict_life_cycle ilc
                                                INNER JOIN infocard_type_configs ict ON ilc.ict_id = ict.id
                                                WHERE ict.infocard_type_category_id = 6
                                                  AND (ict.creation = 2
                                                       OR ict.inc = 1) ) AS ictlc ON lcs.life_cycle_id = ictlc.life_cycle_id
                                             INNER JOIN life_cycles lc ON lc.id = lcs.life_cycle_id
                                             WHERE (cell_duplicate = 1
                                                    OR cell_invalid = 1
                                                    OR cell_missing = 1
                                                    OR lc.ordinal < 0)
                                               AND (lc.creation = 2
                                                    OR lc.inc = 1))
                                          OR EXISTS
                                            (SELECT DISTINCT ictns.number_id
                                             FROM ict_number_series_cells ictns
                                             INNER JOIN
                                               (SELECT DISTINCT template_number_id
                                                FROM infocard_type_configs ict
                                                WHERE template_number_id IS NOT NULL
                                                  AND infocard_type_category_id = 6
                                                  AND (ict.creation = 2
                                                       OR ict.inc = 1) ) AS nsids ON ictns.number_id = nsids.template_number_id
                                             INNER JOIN ict_number_series ns ON ns.id = ictns.number_id
                                             WHERE (cell_duplicate = 1
                                                    OR cell_invalid = 1
                                                    OR cell_missing = 1
                                                    OR ns.ordinal < 0)
                                               AND (ns.creation = 2
                                                    OR ns.inc = 1))
                                          OR EXISTS
                                            (SELECT DISTINCT ictns.number_id
                                             FROM ict_number_series_cells ictns
                                             INNER JOIN
                                               (SELECT DISTINCT course_number_id
                                                FROM infocard_type_configs ict
                                                WHERE course_number_id IS NOT NULL
                                                  AND infocard_type_category_id = 6
                                                  AND (ict.creation = 2
                                                       OR ict.inc = 1) ) AS nsids ON ictns.number_id = nsids.course_number_id
                                             INNER JOIN ict_number_series ns ON ns.id = ictns.number_id
                                             WHERE (cell_duplicate = 1
                                                    OR cell_invalid = 1
                                                    OR cell_missing = 1
                                                    OR ns.ordinal < 0)
                                               AND (ns.creation = 2
                                                    OR ns.inc = 1))
                                          OR EXISTS
                                            (SELECT DISTINCT ptids.packet_type_id
                                             FROM packet_type_cells pt
                                             INNER JOIN
                                               (SELECT DISTINCT packet_type_id
                                                FROM infocard_type_configs ict
                                                WHERE packet_type_id IS NOT NULL
                                                  AND infocard_type_category_id = 6
                                                  AND (ict.creation = 2
                                                       OR ict.inc = 1) ) AS ptids ON pt.packet_type_id = ptids.packet_type_id
                                             INNER JOIN packet_types pts ON pts.id = pt.packet_type_id
                                             WHERE cell_duplicate = 1
                                               OR cell_invalid = 1
                                               OR cell_missing = 1
                                               OR pts.ordinal < 0)
                                          OR EXISTS
                                            (SELECT DISTINCT ictmr.manual_role_id
                                             FROM manually_role_cells mrc
                                             INNER JOIN
                                               (SELECT DISTINCT manual_role_id
                                                FROM ict_ds_role idr
                                                INNER JOIN infocard_type_configs ict ON idr.ict_id = ict.id
                                                WHERE idr.auto_role_id IS NULL
                                                  AND ict.infocard_type_category_id = 6
                                                  AND (ict.creation = 2
                                                       OR ict.inc = 1) ) AS ictmr ON mrc.manually_role_id = ictmr.manual_role_id
                                             INNER JOIN manually_roles mr ON mr.id = mrc.manually_role_id
                                             WHERE cell_duplicate = 1
                                               OR cell_invalid = 1
                                               OR cell_missing = 1
                                               OR mr.ordinal < 0)) ), 2)
WHERE id = 26

UPDATE dataset_management
SET dataset_status_id = ISNULL (
                                  (SELECT 1
                                   WHERE EXISTS
                                       (SELECT 1
                                        FROM general_settings
                                        WHERE name = 'Training'
                                          AND is_active = 1)
                                     AND (NOT EXISTS
                                            (SELECT top 1 1
                                             FROM infocard_type_configs ict
                                             WHERE ict.infocard_type_category_id = 7
                                               AND (ict.creation = 2
                                                    OR ict.inc = 1))
                                          OR EXISTS
                                            (SELECT DISTINCT ict.id
                                             FROM infocard_type_config_cells ictc
                                             INNER JOIN infocard_type_configs ict ON ictc.infocard_type_config_id = ict.id
                                             WHERE ict.infocard_type_category_id = 7
                                               AND (cell_duplicate = 1
                                                    OR cell_invalid = 1
                                                    OR cell_missing = 1)
                                               AND (ict.creation = 2
                                                    OR ict.inc = 1) )
                                          OR EXISTS
                                            (SELECT DISTINCT ec.ebu_id
                                             FROM ebu_cells ec
                                             INNER JOIN
                                               (SELECT DISTINCT ebu_id
                                                FROM ict_ebu
                                                INNER JOIN infocard_type_configs ict ON ict_ebu.ict_id = ict.id
                                                WHERE ict.infocard_type_category_id = 7
                                                  AND (ict.creation = 2
                                                       OR ict.inc = 1) ) AS ie ON ec.ebu_id = ie.ebu_id
                                             INNER JOIN ebu e ON ec.ebu_id = e.id
                                             WHERE cell_duplicate = 1
                                               OR cell_invalid = 1
                                               OR cell_missing = 1
                                               OR e.ordinal < 0)
                                          OR EXISTS
                                            (SELECT DISTINCT cfict.custom_field_id
                                             FROM custom_field_cells cfs
                                             INNER JOIN
                                               (SELECT DISTINCT custom_field_id
                                                FROM custom_field_ict cfi
                                                INNER JOIN infocard_type_configs ict ON cfi.ict_id = ict.id
                                                WHERE ict.infocard_type_category_id = 7
                                                  AND (ict.creation = 2
                                                       OR ict.inc = 1) ) AS cfict ON cfs.custom_field_id = cfict.custom_field_id
                                             INNER JOIN custom_fields cf ON cf.id = cfs.custom_field_id
                                             WHERE cell_duplicate = 1
                                               OR cell_invalid = 1
                                               OR cell_missing = 1
                                               OR cf.ordinal < 0)
                                          OR EXISTS
                                            (SELECT DISTINCT ictlc.life_cycle_id
                                             FROM life_cycle_cells lcs
                                             INNER JOIN
                                               (SELECT DISTINCT life_cycle_id
                                                FROM ict_life_cycle ilc
                                                INNER JOIN infocard_type_configs ict ON ilc.ict_id = ict.id
                                                WHERE ict.infocard_type_category_id = 7
                                                  AND (ict.creation = 2
                                                       OR ict.inc = 1) ) AS ictlc ON lcs.life_cycle_id = ictlc.life_cycle_id
                                             INNER JOIN life_cycles lc ON lc.id = lcs.life_cycle_id
                                             WHERE (cell_duplicate = 1
                                                    OR cell_invalid = 1
                                                    OR cell_missing = 1
                                                    OR lc.ordinal < 0)
                                               AND (lc.creation = 2
                                                    OR lc.inc = 1))
                                          OR EXISTS
                                            (SELECT DISTINCT ictns.number_id
                                             FROM ict_number_series_cells ictns
                                             INNER JOIN
                                               (SELECT DISTINCT template_number_id
                                                FROM infocard_type_configs ict
                                                WHERE template_number_id IS NOT NULL
                                                  AND infocard_type_category_id = 7
                                                  AND (ict.creation = 2
                                                       OR ict.inc = 1) ) AS nsids ON ictns.number_id = nsids.template_number_id
                                             INNER JOIN ict_number_series ns ON ns.id = ictns.number_id
                                             WHERE (cell_duplicate = 1
                                                    OR cell_invalid = 1
                                                    OR cell_missing = 1
                                                    OR ns.ordinal < 0)
                                               AND (ns.creation = 2
                                                    OR ns.inc = 1))
                                          OR EXISTS
                                            (SELECT DISTINCT ictns.number_id
                                             FROM ict_number_series_cells ictns
                                             INNER JOIN
                                               (SELECT DISTINCT course_number_id
                                                FROM infocard_type_configs ict
                                                WHERE course_number_id IS NOT NULL
                                                  AND infocard_type_category_id = 7
                                                  AND (ict.creation = 2
                                                       OR ict.inc = 1) ) AS nsids ON ictns.number_id = nsids.course_number_id
                                             INNER JOIN ict_number_series ns ON ns.id = ictns.number_id
                                             WHERE (cell_duplicate = 1
                                                    OR cell_invalid = 1
                                                    OR cell_missing = 1
                                                    OR ns.ordinal < 0)
                                               AND (ns.creation = 2
                                                    OR ns.inc = 1))
                                          OR EXISTS
                                            (SELECT DISTINCT ptids.packet_type_id
                                             FROM packet_type_cells pt
                                             INNER JOIN
                                               (SELECT DISTINCT packet_type_id
                                                FROM infocard_type_configs ict
                                                WHERE packet_type_id IS NOT NULL
                                                  AND infocard_type_category_id = 7
                                                  AND (ict.creation = 2
                                                       OR ict.inc = 1) ) AS ptids ON pt.packet_type_id = ptids.packet_type_id
                                             INNER JOIN packet_types pts ON pts.id = pt.packet_type_id
                                             WHERE cell_duplicate = 1
                                               OR cell_invalid = 1
                                               OR cell_missing = 1
                                               OR pts.ordinal < 0)
                                          OR EXISTS
                                            (SELECT DISTINCT ictmr.manual_role_id
                                             FROM manually_role_cells mrc
                                             INNER JOIN
                                               (SELECT DISTINCT manual_role_id
                                                FROM ict_ds_role idr
                                                INNER JOIN infocard_type_configs ict ON idr.ict_id = ict.id
                                                WHERE idr.auto_role_id IS NULL
                                                  AND ict.infocard_type_category_id = 7
                                                  AND (ict.creation = 2
                                                       OR ict.inc = 1) ) AS ictmr ON mrc.manually_role_id = ictmr.manual_role_id
                                             INNER JOIN manually_roles mr ON mr.id = mrc.manually_role_id
                                             WHERE cell_duplicate = 1
                                               OR cell_invalid = 1
                                               OR cell_missing = 1
                                               OR mr.ordinal < 0)) ), 2)
WHERE id = 25

UPDATE dataset_management
SET dataset_status_id = ISNULL (
                                  (SELECT 1
                                   WHERE EXISTS
                                       (SELECT 1
                                        FROM general_settings
                                        WHERE name = 'Exams'
                                          AND is_active = 1)
                                     AND (NOT EXISTS
                                            (SELECT top 1 1
                                             FROM infocard_type_configs ict
                                             WHERE ict.infocard_type_category_id = 8
                                               AND (ict.creation = 2
                                                    OR ict.inc = 1))
                                          OR EXISTS
                                            (SELECT DISTINCT ict.id
                                             FROM infocard_type_config_cells ictc
                                             INNER JOIN infocard_type_configs ict ON ictc.infocard_type_config_id = ict.id
                                             WHERE ict.infocard_type_category_id = 8
                                               AND (cell_duplicate = 1
                                                    OR cell_invalid = 1
                                                    OR cell_missing = 1)
                                               AND (ict.creation = 2
                                                    OR ict.inc = 1) )
                                          OR EXISTS
                                            (SELECT DISTINCT ec.ebu_id
                                             FROM ebu_cells ec
                                             INNER JOIN
                                               (SELECT DISTINCT ebu_id
                                                FROM ict_ebu
                                                INNER JOIN infocard_type_configs ict ON ict_ebu.ict_id = ict.id
                                                WHERE ict.infocard_type_category_id = 8
                                                  AND (ict.creation = 2
                                                       OR ict.inc = 1) ) AS ie ON ec.ebu_id = ie.ebu_id
                                             INNER JOIN ebu e ON ec.ebu_id = e.id
                                             WHERE cell_duplicate = 1
                                               OR cell_invalid = 1
                                               OR cell_missing = 1
                                               OR e.ordinal < 0)
                                          OR EXISTS
                                            (SELECT DISTINCT cfict.custom_field_id
                                             FROM custom_field_cells cfs
                                             INNER JOIN
                                               (SELECT DISTINCT custom_field_id
                                                FROM custom_field_ict cfi
                                                INNER JOIN infocard_type_configs ict ON cfi.ict_id = ict.id
                                                WHERE ict.infocard_type_category_id = 8
                                                  AND (ict.creation = 2
                                                       OR ict.inc = 1) ) AS cfict ON cfs.custom_field_id = cfict.custom_field_id
                                             INNER JOIN custom_fields cf ON cf.id = cfs.custom_field_id
                                             WHERE cell_duplicate = 1
                                               OR cell_invalid = 1
                                               OR cell_missing = 1
                                               OR cf.ordinal < 0)
                                          OR EXISTS
                                            (SELECT DISTINCT ictlc.life_cycle_id
                                             FROM life_cycle_cells lcs
                                             INNER JOIN
                                               (SELECT DISTINCT life_cycle_id
                                                FROM ict_life_cycle ilc
                                                INNER JOIN infocard_type_configs ict ON ilc.ict_id = ict.id
                                                WHERE ict.infocard_type_category_id = 8
                                                  AND (ict.creation = 2
                                                       OR ict.inc = 1) ) AS ictlc ON lcs.life_cycle_id = ictlc.life_cycle_id
                                             INNER JOIN life_cycles lc ON lc.id = lcs.life_cycle_id
                                             WHERE (cell_duplicate = 1
                                                    OR cell_invalid = 1
                                                    OR cell_missing = 1
                                                    OR lc.ordinal < 0)
                                               AND (lc.creation = 2
                                                    OR lc.inc = 1))
                                          OR EXISTS
                                            (SELECT DISTINCT ictns.number_id
                                             FROM ict_number_series_cells ictns
                                             INNER JOIN
                                               (SELECT DISTINCT template_number_id
                                                FROM infocard_type_configs ict
                                                WHERE template_number_id IS NOT NULL
                                                  AND infocard_type_category_id = 8
                                                  AND (ict.creation = 2
                                                       OR ict.inc = 1) ) AS nsids ON ictns.number_id = nsids.template_number_id
                                             INNER JOIN ict_number_series ns ON ns.id = ictns.number_id
                                             WHERE (cell_duplicate = 1
                                                    OR cell_invalid = 1
                                                    OR cell_missing = 1
                                                    OR ns.ordinal < 0)
                                               AND (ns.creation = 2
                                                    OR ns.inc = 1))
                                          OR EXISTS
                                            (SELECT DISTINCT ictns.number_id
                                             FROM ict_number_series_cells ictns
                                             INNER JOIN
                                               (SELECT DISTINCT course_number_id
                                                FROM infocard_type_configs ict
                                                WHERE course_number_id IS NOT NULL
                                                  AND infocard_type_category_id = 8
                                                  AND (ict.creation = 2
                                                       OR ict.inc = 1) ) AS nsids ON ictns.number_id = nsids.course_number_id
                                             INNER JOIN ict_number_series ns ON ns.id = ictns.number_id
                                             WHERE (cell_duplicate = 1
                                                    OR cell_invalid = 1
                                                    OR cell_missing = 1
                                                    OR ns.ordinal < 0)
                                               AND (ns.creation = 2
                                                    OR ns.inc = 1))
                                          OR EXISTS
                                            (SELECT DISTINCT ptids.packet_type_id
                                             FROM packet_type_cells pt
                                             INNER JOIN
                                               (SELECT DISTINCT packet_type_id
                                                FROM infocard_type_configs ict
                                                WHERE packet_type_id IS NOT NULL
                                                  AND infocard_type_category_id = 8
                                                  AND (ict.creation = 2
                                                       OR ict.inc = 1) ) AS ptids ON pt.packet_type_id = ptids.packet_type_id
                                             INNER JOIN packet_types pts ON pts.id = pt.packet_type_id
                                             WHERE cell_duplicate = 1
                                               OR cell_invalid = 1
                                               OR cell_missing = 1
                                               OR pts.ordinal < 0)
                                          OR EXISTS
                                            (SELECT DISTINCT ictmr.manual_role_id
                                             FROM manually_role_cells mrc
                                             INNER JOIN
                                               (SELECT DISTINCT manual_role_id
                                                FROM ict_ds_role idr
                                                INNER JOIN infocard_type_configs ict ON idr.ict_id = ict.id
                                                WHERE idr.auto_role_id IS NULL
                                                  AND ict.infocard_type_category_id = 8
                                                  AND (ict.creation = 2
                                                       OR ict.inc = 1) ) AS ictmr ON mrc.manually_role_id = ictmr.manual_role_id
                                             INNER JOIN manually_roles mr ON mr.id = mrc.manually_role_id
                                             WHERE cell_duplicate = 1
                                               OR cell_invalid = 1
                                               OR cell_missing = 1
                                               OR mr.ordinal < 0)) ), 2)
WHERE id = 23

UPDATE dataset_management
SET dataset_status_id = ISNULL (
                                  (SELECT 1
                                   WHERE EXISTS
                                       (SELECT 1
                                        FROM general_settings
                                        WHERE name = 'Submissions Locker'
                                          AND is_active = 1)
                                     AND (NOT EXISTS
                                            (SELECT top 1 1
                                             FROM infocard_type_configs ict
                                             WHERE ict.infocard_type_category_id = 9
                                               AND (ict.creation = 2
                                                    OR ict.inc = 1))
                                          OR EXISTS
                                            (SELECT DISTINCT ict.id
                                             FROM infocard_type_config_cells ictc
                                             INNER JOIN infocard_type_configs ict ON ictc.infocard_type_config_id = ict.id
                                             WHERE ict.infocard_type_category_id = 9
                                               AND (cell_duplicate = 1
                                                    OR cell_invalid = 1
                                                    OR cell_missing = 1)
                                               AND (ict.creation = 2
                                                    OR ict.inc = 1) )
                                          OR EXISTS
                                            (SELECT DISTINCT ec.ebu_id
                                             FROM ebu_cells ec
                                             INNER JOIN
                                               (SELECT DISTINCT ebu_id
                                                FROM ict_ebu
                                                INNER JOIN infocard_type_configs ict ON ict_ebu.ict_id = ict.id
                                                WHERE ict.infocard_type_category_id = 9
                                                  AND (ict.creation = 2
                                                       OR ict.inc = 1) ) AS ie ON ec.ebu_id = ie.ebu_id
                                             INNER JOIN ebu e ON ec.ebu_id = e.id
                                             WHERE cell_duplicate = 1
                                               OR cell_invalid = 1
                                               OR cell_missing = 1
                                               OR e.ordinal < 0)
                                          OR EXISTS
                                            (SELECT DISTINCT cfict.custom_field_id
                                             FROM custom_field_cells cfs
                                             INNER JOIN
                                               (SELECT DISTINCT custom_field_id
                                                FROM custom_field_ict cfi
                                                INNER JOIN infocard_type_configs ict ON cfi.ict_id = ict.id
                                                WHERE ict.infocard_type_category_id = 9
                                                  AND (ict.creation = 2
                                                       OR ict.inc = 1) ) AS cfict ON cfs.custom_field_id = cfict.custom_field_id
                                             INNER JOIN custom_fields cf ON cf.id = cfs.custom_field_id
                                             WHERE cell_duplicate = 1
                                               OR cell_invalid = 1
                                               OR cell_missing = 1
                                               OR cf.ordinal < 0)
                                          OR EXISTS
                                            (SELECT DISTINCT ictlc.life_cycle_id
                                             FROM life_cycle_cells lcs
                                             INNER JOIN
                                               (SELECT DISTINCT life_cycle_id
                                                FROM ict_life_cycle ilc
                                                INNER JOIN infocard_type_configs ict ON ilc.ict_id = ict.id
                                                WHERE ict.infocard_type_category_id = 9
                                                  AND (ict.creation = 2
                                                       OR ict.inc = 1) ) AS ictlc ON lcs.life_cycle_id = ictlc.life_cycle_id
                                             INNER JOIN life_cycles lc ON lc.id = lcs.life_cycle_id
                                             WHERE (cell_duplicate = 1
                                                    OR cell_invalid = 1
                                                    OR cell_missing = 1
                                                    OR lc.ordinal < 0)
                                               AND (lc.creation = 2
                                                    OR lc.inc = 1))
                                          OR EXISTS
                                            (SELECT DISTINCT ictns.number_id
                                             FROM ict_number_series_cells ictns
                                             INNER JOIN
                                               (SELECT DISTINCT template_number_id
                                                FROM infocard_type_configs ict
                                                WHERE template_number_id IS NOT NULL
                                                  AND infocard_type_category_id = 9
                                                  AND (ict.creation = 2
                                                       OR ict.inc = 1) ) AS nsids ON ictns.number_id = nsids.template_number_id
                                             INNER JOIN ict_number_series ns ON ns.id = ictns.number_id
                                             WHERE (cell_duplicate = 1
                                                    OR cell_invalid = 1
                                                    OR cell_missing = 1
                                                    OR ns.ordinal < 0)
                                               AND (ns.creation = 2
                                                    OR ns.inc = 1))
                                          OR EXISTS
                                            (SELECT DISTINCT ictns.number_id
                                             FROM ict_number_series_cells ictns
                                             INNER JOIN
                                               (SELECT DISTINCT course_number_id
                                                FROM infocard_type_configs ict
                                                WHERE course_number_id IS NOT NULL
                                                  AND infocard_type_category_id = 9
                                                  AND (ict.creation = 2
                                                       OR ict.inc = 1) ) AS nsids ON ictns.number_id = nsids.course_number_id
                                             INNER JOIN ict_number_series ns ON ns.id = ictns.number_id
                                             WHERE (cell_duplicate = 1
                                                    OR cell_invalid = 1
                                                    OR cell_missing = 1
                                                    OR ns.ordinal < 0)
                                               AND (ns.creation = 2
                                                    OR ns.inc = 1))
                                          OR EXISTS
                                            (SELECT DISTINCT ptids.packet_type_id
                                             FROM packet_type_cells pt
                                             INNER JOIN
                                               (SELECT DISTINCT packet_type_id
                                                FROM infocard_type_configs ict
                                                WHERE packet_type_id IS NOT NULL
                                                  AND infocard_type_category_id = 9
                                                  AND (ict.creation = 2
                                                       OR ict.inc = 1) ) AS ptids ON pt.packet_type_id = ptids.packet_type_id
                                             INNER JOIN packet_types pts ON pts.id = pt.packet_type_id
                                             WHERE cell_duplicate = 1
                                               OR cell_invalid = 1
                                               OR cell_missing = 1
                                               OR pts.ordinal < 0)
                                          OR EXISTS
                                            (SELECT DISTINCT ictmr.manual_role_id
                                             FROM manually_role_cells mrc
                                             INNER JOIN
                                               (SELECT DISTINCT manual_role_id
                                                FROM ict_ds_role idr
                                                INNER JOIN infocard_type_configs ict ON idr.ict_id = ict.id
                                                WHERE idr.auto_role_id IS NULL
                                                  AND ict.infocard_type_category_id = 9
                                                  AND (ict.creation = 2
                                                       OR ict.inc = 1) ) AS ictmr ON mrc.manually_role_id = ictmr.manual_role_id
                                             INNER JOIN manually_roles mr ON mr.id = mrc.manually_role_id
                                             WHERE cell_duplicate = 1
                                               OR cell_invalid = 1
                                               OR cell_missing = 1
                                               OR mr.ordinal < 0)) ), 2)
WHERE id = 21

UPDATE dataset_management
SET dataset_status_id = CASE
                            WHEN EXISTS
                                   (SELECT 1
                                    FROM dataset_management
                                    WHERE dataset_status_id = 1
                                      AND (id >= 18
                                           AND id <= 26) ) THEN 1
                            ELSE 2
                        END
WHERE id = 17

UPDATE dataset_management
SET dataset_status_id = ISNULL(
                                 (SELECT 1
                                  WHERE NOT EXISTS
                                      (SELECT TOP 1 1
                                       FROM manually_roles
                                       WHERE ordinal > 0)
                                    OR EXISTS
                                      (SELECT DISTINCT mr.id
                                       FROM manually_role_cells mrc
                                       INNER JOIN manually_roles mr ON mrc.manually_role_id = mr.id
                                       AND mr.ordinal > 0
                                       WHERE mrc.cell_duplicate = 1
                                         OR mrc.cell_invalid = 1
                                         OR mrc.cell_missing = 1)
                                    OR EXISTS
                                      (SELECT DISTINCT ec.ebu_id
                                       FROM ebu_cells ec
                                       INNER JOIN
                                         (SELECT DISTINCT mre.ebu_id
                                          FROM manually_role_ebu mre
                                          INNER JOIN manually_roles mr ON mre.manually_role_id = mr.id
                                          AND mr.ordinal > 0) AS me ON ec.ebu_id = me.ebu_id
                                       INNER JOIN ebu e ON e.id = ec.ebu_id
                                       WHERE ec.cell_duplicate = 1
                                         OR ec.cell_invalid = 1
                                         OR ec.cell_missing = 1
                                         OR e.ordinal < 0) ), 2)
WHERE id = 39

UPDATE dataset_management
SET dataset_status_id = ISNULL(
                                 (SELECT 1
                                  WHERE NOT EXISTS
                                      (SELECT TOP 1 1
                                       FROM autogen_roles)) , 2)
WHERE id = 38

UPDATE dataset_management
SET dataset_status_id = CASE
                            WHEN EXISTS
                                   (SELECT 1
                                    FROM dataset_management
                                    WHERE (NOT EXISTS
                                             (SELECT TOP 1 1
                                              FROM autogen_roles)
                                           AND NOT EXISTS
                                             (SELECT TOP 1 1
                                              FROM manually_roles
                                              WHERE ordinal > 0))
                                      OR ((id = 38
                                           AND (dataset_status_id = 1
                                                AND EXISTS
                                                  (SELECT TOP 1 1
                                                   FROM autogen_roles)))
                                          OR (id = 39
                                              AND (dataset_status_id = 1
                                                   AND EXISTS
                                                     (SELECT TOP 1 1
                                                      FROM manually_roles
                                                      WHERE ordinal > 0)))) ) THEN 1
                            ELSE 2
                        END
WHERE id = 29

UPDATE dataset_management
SET dataset_status_id = ISNULL(
                                 (SELECT 1
                                  WHERE NOT EXISTS
                                      (SELECT TOP 1 1
                                       FROM group_activities)
                                    OR EXISTS
                                      (SELECT DISTINCT gac.group_activity_id
                                       FROM group_activity_cells gac
                                       INNER JOIN group_activities ga ON gac.group_activity_id = ga.id
                                       WHERE gac.cell_duplicate = 1
                                         OR gac.cell_invalid = 1
                                         OR gac.cell_missing = 1) ) , 2)
WHERE id = 12

UPDATE dataset_management
SET dataset_status_id = 2
WHERE id = 13

UPDATE dataset_management
SET dataset_status_id = 2
WHERE id = 14

UPDATE dataset_management
SET dataset_status_id = 2
WHERE id = 41

UPDATE dataset_management
SET dataset_status_id = 2
WHERE id = 42

UPDATE dataset_management
SET dataset_status_id = 2
WHERE id = 15

UPDATE dataset_management
SET dataset_status_id = 2
WHERE id = 16

UPDATE dataset_management
SET dataset_status_id = ISNULL(
                                 (SELECT 1
                                  WHERE NOT EXISTS
                                      (SELECT TOP 1 1
                                       FROM packet_types
                                       WHERE ordinal > 0)
                                    OR EXISTS
                                      (SELECT DISTINCT pt.id
                                       FROM packet_type_cells ptc
                                       INNER JOIN packet_types pt ON ptc.packet_type_id = pt.id
                                       AND pt.ordinal > 0
                                       WHERE ptc.cell_duplicate = 1
                                         OR ptc.cell_invalid = 1
                                         OR ptc.cell_missing = 1)
                                    OR EXISTS
                                      (SELECT DISTINCT ec.ebu_id
                                       FROM ebu_cells ec
                                       INNER JOIN
                                         (SELECT DISTINCT ept.ebu_id
                                          FROM ebu_packet_type ept
                                          INNER JOIN packet_types pt ON ept.packet_type_id = pt.id
                                          AND pt.ordinal > 0) AS pe ON ec.ebu_id = pe.ebu_id
                                       INNER JOIN ebu e ON e.id = ec.ebu_id
                                       WHERE ec.cell_duplicate = 1
                                         OR ec.cell_invalid = 1
                                         OR ec.cell_missing = 1
                                         OR e.ordinal < 0)
                                    OR EXISTS
                                      (SELECT DISTINCT dwc.document_workflow_id
                                       FROM document_workflow_cells dwc
                                       INNER JOIN
                                         (SELECT DISTINCT ptdw.document_workflow_id
                                          FROM packet_type_document_workflows ptdw
                                          INNER JOIN packet_types pt ON ptdw.packet_type_id = pt.id
                                          AND pt.ordinal > 0) AS pd ON dwc.document_workflow_id = pd.document_workflow_id
                                       INNER JOIN document_workflows dw ON dw.id = dwc.document_workflow_id
                                       WHERE dwc.cell_duplicate = 1
                                         OR dwc.cell_invalid = 1
                                         OR dwc.cell_missing = 1
                                         OR dw.ordinal < 0)
                                    OR EXISTS
                                      (SELECT DISTINCT pnsc.pt_number_series_id
                                       FROM pt_number_series_cells pnsc
                                       INNER JOIN
                                         (SELECT DISTINCT pt.pt_number_series_id
                                          FROM packet_types pt
                                          INNER JOIN pt_number_series pns ON pt.pt_number_series_id = pns.id
                                          AND pt.ordinal > 0
                                          WHERE pt.pt_number_series_id IS NOT NULL) AS pd ON pnsc.pt_number_series_id = pd.pt_number_series_id
                                       INNER JOIN pt_number_series ptns ON ptns.id = pnsc.pt_number_series_id
                                       WHERE pnsc.cell_duplicate = 1
                                         OR pnsc.cell_invalid = 1
                                         OR pnsc.cell_missing = 1
                                         OR ptns.ordinal < 0) ), 2)
WHERE id = 32

UPDATE dataset_management
SET dataset_status_id = ISNULL(
                                 (SELECT 1
                                  WHERE NOT exists
                                      (SELECT TOP 1 1
                                       FROM vault_publishing_setting
                                       WHERE ordinal > 0 )
                                    OR exists
                                      (SELECT DISTINCT vpsc.vault_setting_id
                                       FROM vault_publishing_setting_cell vpsc
                                       INNER JOIN vault_publishing_setting vps ON vps.id = vpsc.vault_setting_id
                                       AND vps.ordinal > 0
                                       WHERE vpsc.cell_duplicate = 1
                                         OR vpsc.cell_invalid = 1
                                         OR vpsc.cell_missing = 1) ), 2)
WHERE id = 10

UPDATE dataset_management
SET dataset_status_id = ISNULL(
                                 (SELECT 1
                                  WHERE NOT EXISTS
                                      (SELECT TOP 1 1
                                       FROM ict_number_series ns
                                       WHERE (ns.creation = 2
                                              OR ns.inc = 1)
                                         AND ns.ordinal > 0)
                                    OR EXISTS
                                      (SELECT DISTINCT ins.id
                                       FROM ict_number_series_cells insc
                                       INNER JOIN ict_number_series ins ON insc.number_id = ins.id
                                       AND ins.ordinal > 0
                                       WHERE (insc.cell_duplicate = 1
                                              OR insc.cell_invalid = 1
                                              OR insc.cell_missing = 1)
                                         AND (ins.creation = 2
                                              OR ins.inc = 1))
                                    OR EXISTS
                                      (SELECT DISTINCT ec.ebu_id
                                       FROM ebu_cells ec
                                       INNER JOIN
                                         (SELECT DISTINCT ens.ebu_id
                                          FROM ebu_number_series ens
                                          INNER JOIN ict_number_series ins ON ens.number_id = ins.id
                                          AND ins.ordinal > 0
                                          WHERE (ins.creation = 2
                                                 OR ins.inc = 1) ) AS inse ON ec.ebu_id = inse.ebu_id
                                       INNER JOIN Ebu e ON e.id = ec.ebu_id
                                       WHERE ec.cell_duplicate = 1
                                         OR ec.cell_invalid = 1
                                         OR ec.cell_missing = 1
                                         OR e.ordinal < 0)
                                    OR EXISTS
                                      (SELECT DISTINCT ictc.infocard_type_config_id
                                       FROM infocard_type_config_cells ictc
                                       INNER JOIN
                                         (SELECT DISTINCT itc.id
                                          FROM ict_number_series ens
                                          INNER JOIN infocard_type_configs itc ON (ens.id = itc.template_number_id
                                                                                   OR ens.id = itc.course_number_id)
                                          AND ens.ordinal > 0
                                          AND itc.ordinal > 0
                                          WHERE (ens.creation = 2
                                                 OR ens.inc = 1) ) AS inse ON ictc.infocard_type_config_id = inse.id
                                       INNER JOIN infocard_type_configs ict ON ictc.infocard_type_config_id =ict.id
                                       AND ict.ordinal > 0
                                       WHERE (ictc.cell_duplicate = 1
                                              OR ictc.cell_invalid = 1
                                              OR ictc.cell_missing = 1
                                              OR ict. ordinal < 0)
                                         AND (ict.creation = 2
                                              OR ict.inc = 1) ) ), 2)
WHERE id = 34UPDATE dataset_management
  SET dataset_status_id = ISNULL(
                                   (SELECT 1
                                    WHERE NOT EXISTS
                                        (SELECT TOP 1 1
                                         FROM pt_number_series
                                         WHERE ordinal > 0)
                                      OR EXISTS
                                        (SELECT DISTINCT pns.id
                                         FROM pt_number_series_cells pnsc
                                         INNER JOIN pt_number_series pns ON pnsc.pt_number_series_id = pns.id
                                         AND pns.ordinal > 0
                                         WHERE pnsc.cell_duplicate = 1
                                           OR pnsc.cell_invalid = 1
                                           OR pnsc.cell_missing = 1)
                                      OR EXISTS
                                        (SELECT DISTINCT ec.ebu_id
                                         FROM ebu_cells ec
                                         INNER JOIN
                                           (SELECT DISTINCT ens.ebu_id
                                            FROM ebu_pt_number_series ens
                                            INNER JOIN pt_number_series pns ON ens.pt_number_series_id = pns.id
                                            AND pns.ordinal > 0) AS pnse ON ec.ebu_id = pnse.ebu_id
                                         INNER JOIN Ebu e ON e.id = ec.ebu_id
                                         WHERE ec.cell_duplicate = 1
                                           OR ec.cell_invalid = 1
                                           OR ec.cell_missing = 1
                                           OR e.ordinal < 0)
                                      OR EXISTS
                                        (SELECT DISTINCT ptc.packet_type_id
                                         FROM packet_type_cells ptc
                                         INNER JOIN
                                           (SELECT DISTINCT pt.id
                                            FROM pt_number_series pns
                                            INNER JOIN packet_types pt ON pns.id = pt.pt_number_series_id
                                            AND pns.ordinal > 0) AS nspt ON ptc.packet_type_id = nspt.id
                                         INNER JOIN packet_types pt ON pt.id = ptc.packet_type_id
                                         WHERE ptc.cell_duplicate = 1
                                           OR ptc.cell_invalid = 1
                                           OR ptc.cell_missing = 1
                                           OR pt.ordinal < 0 ) ), 2) WHERE id = 35

UPDATE dataset_management
SET dataset_status_id = CASE
                            WHEN EXISTS
                                   (SELECT 1
                                    FROM dataset_management
                                    WHERE (NOT EXISTS
                                             (SELECT TOP 1 1
                                              FROM ict_number_series ns
                                              WHERE (ns.creation = 2
                                                     OR ns.inc = 1)
                                                AND ns.ordinal > 0)
                                           AND NOT EXISTS
                                             (SELECT TOP 1 1
                                              FROM pt_number_series
                                              WHERE ordinal > 0))
                                      OR ((id = 34
                                           AND (dataset_status_id = 1
                                                AND EXISTS
                                                  (SELECT TOP 1 1
                                                   FROM ict_number_series ns
                                                   WHERE (ns.creation = 2
                                                          OR ns.inc = 1)
                                                     AND ns.ordinal > 0)))
                                          OR (id = 35
                                              AND (dataset_status_id = 1
                                                   AND EXISTS
                                                     (SELECT TOP 1 1
                                                      FROM pt_number_series
                                                      WHERE ordinal > 0)))) ) THEN 1
                            ELSE 2
                        END
WHERE id = 30

UPDATE dataset_management
SET dataset_status_id = ISNULL(
                                 (SELECT 1
                                  WHERE EXISTS
                                      (SELECT DISTINCT ptns.id
                                       FROM custom_field_cells cfc
                                       INNER JOIN custom_fields ptns ON cfc.custom_field_id = ptns.id
                                       AND ptns.ordinal > 0
                                       WHERE cfc.cell_duplicate = 1
                                         OR cfc.cell_invalid = 1
                                         OR cfc.cell_missing = 1)
                                    OR EXISTS
                                      (SELECT DISTINCT itcc.infocard_type_config_id
                                       FROM infocard_type_config_cells itcc
                                       INNER JOIN
                                         (SELECT DISTINCT cfi.ict_id
                                          FROM custom_field_ict cfi
                                          INNER JOIN custom_fields cf ON cfi.custom_field_id = cf.id
                                          AND cf.ordinal > 0) AS ci ON itcc.infocard_type_config_id = ci.ict_id
                                       INNER JOIN infocard_type_configs itc ON itc.id = itcc.infocard_type_config_id
                                       WHERE itcc.cell_duplicate = 1
                                         OR itcc.cell_invalid = 1
                                         OR itcc.cell_missing = 1
                                         OR itc.ordinal < 0)
                                    OR EXISTS
                                      (SELECT DISTINCT ptc.packet_type_id
                                       FROM packet_type_cells ptc
                                       INNER JOIN
                                         (SELECT DISTINCT cfpt.packet_type_id
                                          FROM custom_field_packet_type cfpt
                                          INNER JOIN custom_fields cf ON cfpt.custom_field_id = cf.id
                                          AND cf.ordinal > 0) AS cp ON ptc.packet_type_id = cp.packet_type_id
                                       INNER JOIN packet_types pt ON pt.id = ptc.packet_type_id
                                       WHERE ptc.cell_duplicate = 1
                                         OR ptc.cell_invalid = 1
                                         OR ptc.cell_missing = 1
                                         OR pt.ordinal < 0)
                                    OR EXISTS
                                      (SELECT DISTINCT dsc.data_structure_id
                                       FROM data_structure_cells dsc
                                       INNER JOIN
                                         (SELECT DISTINCT cfds.data_structure_id
                                          FROM custom_field_data_structure cfds
                                          INNER JOIN custom_fields cf ON cfds.custom_field_id = cf.id
                                          AND cf.ordinal > 0) AS cd ON dsc.data_structure_id = cd.data_structure_id
                                       INNER JOIN data_structures ds ON ds.id = dsc.data_structure_id
                                       WHERE dsc.cell_duplicate = 1
                                         OR dsc.cell_invalid = 1
                                         OR dsc.cell_missing = 1
                                         OR ds.ordinal < 0) ), 2)
WHERE id = 31

UPDATE dataset_management
SET dataset_status_id = CASE
                            WHEN exists
                                   (SELECT TOP 1 1
                                    FROM mc_servers
                                    WHERE is_deleted IS NULL ) THEN 2
                            ELSE 1
                        END
WHERE id = 1

UPDATE dataset_management
SET dataset_status_id = CASE
                            WHEN exists
                                   (SELECT TOP 1 1
                                    FROM general_settings
                                    WHERE id <> 1
                                      AND is_checked = 1 ) THEN 2
                            ELSE 1
                        END
WHERE id = 2

UPDATE dataset_management
SET dataset_status_id = ISNULL(
                                 (SELECT 1
                                  WHERE (NOT EXISTS
                                           (SELECT TOP 1 1
                                            FROM vault_publishing_publish_templates
                                            WHERE ordinal > 0)
                                         OR EXISTS
                                           (SELECT DISTINCT vpptc.vault_template_id
                                            FROM vault_publishing_publish_template_cells vpptc
                                            INNER JOIN vault_publishing_publish_templates vppt ON vppt.id = vpptc.vault_template_id
                                            AND vppt.ordinal > 0
                                            WHERE vpptc.cell_duplicate = 1
                                              OR vpptc.cell_invalid = 1
                                              OR vpptc.cell_missing = 1)
                                         OR EXISTS
                                           (SELECT DISTINCT vpsc.vault_setting_id
                                            FROM vault_publishing_setting_cell vpsc
                                            INNER JOIN
                                              (SELECT DISTINCT vps.id
                                               FROM vault_publish_template_setting_phase vpt_vsp
                                               INNER JOIN vault_setting_phase vsp ON vpt_vsp.vault_setting_phase_id = vsp.id
                                               INNER JOIN vault_publishing_setting vps ON vsp.vault_setting_id = vps.id
                                               AND vps.ordinal > 0) AS vps_vpt ON vpsc.vault_setting_id = vps_vpt.id
                                            WHERE vpsc.cell_duplicate = 1
                                              OR vpsc.cell_invalid = 1
                                              OR vpsc.cell_missing = 1)) ), 2)
WHERE id = 36

UPDATE dataset_management
SET dataset_status_id = CASE
                            WHEN EXISTS
                                   (SELECT 1
                                    FROM dataset_management
                                    WHERE (NOT EXISTS
                                             (SELECT TOP 1 1
                                              FROM vault_publishing_native_templates
                                              WHERE ordinal > 0)
                                           AND NOT EXISTS
                                             (SELECT TOP 1 1
                                              FROM vault_publishing_publish_templates
                                              WHERE ordinal > 0))
                                      OR ((id = 36
                                           AND (dataset_status_id = 1
                                                AND EXISTS
                                                  (SELECT TOP 1 1
                                                   FROM vault_publishing_publish_templates
                                                   WHERE ordinal > 0)))
                                          OR (id = 37
                                              AND (dataset_status_id = 1
                                                   AND EXISTS
                                                     (SELECT TOP 1 1
                                                      FROM vault_publishing_native_templates
                                                      WHERE ordinal > 0)))) ) THEN 1
                            ELSE 2
                        END
WHERE id = 11

UPDATE dataset_management
SET dataset_status_id = 2
WHERE id = 33
  OR id = 43
  OR id = 44
```