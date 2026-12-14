-- ====================================================
-- v1.3.21 分配明細各自指定穀倉
-- 解決：同一資產編號分屬不同穀倉保管（例：0510-002-001-000015
--       1號穀倉 趙聰紋 13 台、3號穀倉 曾信樺 2 台）
-- 在 Supabase → SQL Editor 整段貼上執行一次（可重複執行）
-- ====================================================

-- Step 1: 分配明細新增「所屬穀倉」欄位（空值 = 沿用資產主檔穀倉）
ALTER TABLE public.asset_allocations
  ADD COLUMN IF NOT EXISTS department_id INT REFERENCES public.departments(id) ON DELETE SET NULL;
COMMENT ON COLUMN public.asset_allocations.department_id IS '此筆分配所屬穀倉；NULL 表示沿用資產主檔穀倉';

-- Step 2: 重建檢視：部門欄改為「分配穀倉優先，否則資產主檔穀倉」
--         既有欄位順序不變，新欄位加在最後（避免 42P16）
CREATE OR REPLACE VIEW public.v_allocations_full AS
SELECT
    al.id                AS allocation_id,
    al.asset_code,
    a.asset_name,
    a.specification,
    a.category_prefix,
    cat.name             AS category_name,
    cat.color_hex        AS category_color,
    cat.icon             AS category_icon,
    a.unit,
    a.total_quantity,
    al.quantity          AS allocation_quantity,
    al.custodian_id,
    cu.name              AS custodian_name,
    al.location_id,
    al.location_name,
    loc.route_order      AS location_route_order,
    al.remarks,
    COALESCE(al.department_id, a.department_id) AS department_id,
    COALESCE(dal.code, d.code)                  AS department_code,
    COALESCE(dal.name, d.name)                  AS department_name,
    al.created_at,
    al.updated_at,
    al.actual_location,
    d.code               AS asset_department_code      -- v1.3.21 資產主檔穀倉（參考用）
FROM public.asset_allocations al
JOIN public.assets a           ON a.asset_code = al.asset_code
LEFT JOIN public.categories cat ON cat.prefix = a.category_prefix
LEFT JOIN public.departments d   ON d.id = a.department_id
LEFT JOIN public.departments dal ON dal.id = al.department_id
LEFT JOIN public.custodians cu   ON cu.id = al.custodian_id
LEFT JOIN public.locations loc   ON loc.id = al.location_id;

-- Step 3: 寫入權限：資產主檔穀倉 或 分配所屬穀倉 的管理員皆可維護
DROP POLICY IF EXISTS p_alloc_write ON public.asset_allocations;
CREATE POLICY p_alloc_write ON public.asset_allocations FOR ALL
    USING (
      is_warehouse_admin_of((SELECT d.code FROM public.departments d JOIN public.assets a ON a.department_id = d.id
                             WHERE a.asset_code = asset_allocations.asset_code))
      OR (department_id IS NOT NULL AND
          is_warehouse_admin_of((SELECT code FROM public.departments WHERE id = asset_allocations.department_id)))
    )
    WITH CHECK (
      is_warehouse_admin_of((SELECT d.code FROM public.departments d JOIN public.assets a ON a.department_id = d.id
                             WHERE a.asset_code = asset_allocations.asset_code))
      OR (department_id IS NOT NULL AND
          is_warehouse_admin_of((SELECT code FROM public.departments WHERE id = asset_allocations.department_id)))
    );

-- Step 4: 修正本次發現的 0510-002-001-000015（依公司系統：趙聰紋→1號穀倉、曾信樺→3號穀倉）
UPDATE public.asset_allocations al
SET department_id = (SELECT id FROM public.departments WHERE code = '1號穀倉')
FROM public.custodians cu
WHERE al.custodian_id = cu.id AND al.asset_code = '0510-002-001-000015' AND cu.name = '趙聰紋';

UPDATE public.asset_allocations al
SET department_id = (SELECT id FROM public.departments WHERE code = '3號穀倉')
FROM public.custodians cu
WHERE al.custodian_id = cu.id AND al.asset_code = '0510-002-001-000015' AND cu.name = '曾信樺';

-- Step 5: 重載 API 架構快取
NOTIFY pgrst, 'reload schema';

-- Step 6: 驗證
SELECT asset_code, custodian_name, department_code, asset_department_code, allocation_quantity
FROM public.v_allocations_full
WHERE asset_code = '0510-002-001-000015'
ORDER BY department_code;
